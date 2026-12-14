# TSF3 and the Windows text input preview (“TSF4”)

*An evidence review for Windows IME developers · Windows build 26300.10251 · MS-RDPETXT v1.0 · PreviewTextContract v1*

**How can an input method work outside the editor process and still respond synchronously to a key?** Microsoft describes one answer in its [TSF3 edit buffer design](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/e671754f-653f-4cdc-a3f7-67275ba96cde). The input method reads a local copy of the editor's text. This makes reads fast. It also creates a question every time the two sides act independently. Which edits has the application actually seen, and which keys has it already acted on?

The [Windows.UI.Input.Preview.Text API](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text?view=winrt-28000) gives developers a second view of that problem. A keyboard processor receives a key together with an edit session. It can mark the key handled, manipulate a composition and submit edits. The public signatures leave open when a change becomes visible to the next key and to the application. Those two moments can differ.

## Names and evidence

The **Text Services Framework (TSF)** connects Windows applications with text services such as an **input method editor (IME)**. In Japanese input, the IME might maintain **にほん** as editable text, offer **日本** as a candidate, then commit the user's choice. The editable interval is a **composition**. A user can spend seconds adjusting it.

| Name in this report | Evidence | Scope of the claim |
| --- | --- | --- |
| **TSF1** | The [classic Windows TSF interfaces](https://learn.microsoft.com/en-us/windows/win32/tsf/text-services-framework) and a separate prototype described below | An in-process text input processor (TIP) requests access to an application's document. The application's TextStore is the interface through which TSF reads and changes text under a lock. A TIP can delegate conversion to another process. |
| **TSF3** | Microsoft explicitly names TSF version 3.0 in [MS-RDPETXT, section 1.3.3.1](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/e671754f-653f-4cdc-a3f7-67275ba96cde) | The document describes a centralized IME host and specifies remote text input over the Remote Desktop Protocol (RDP). It leaves the local implementation and third-party activation path largely unspecified. |
| **TSF4** | Our shorthand for the Windows Runtime (WinRT) namespace [Windows.UI.Input.Preview.Text](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text?view=winrt-28000) | SDK declarations and installed runtime metadata establish the API surface. We found no Microsoft source in this review identifying the namespace as TSF4 or establishing that it descends directly from TSF3. |

**The strongest connection is architectural.** Both sources address how to give an input method access to text, keys and composition state across a boundary. The RDP specification describes how two parties reconcile changes. The preview describes what a provider can ask Windows to do. Similar names alone cannot transfer guarantees between them.

This review uses the [19 November 2024 publication of MS-RDPETXT](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/cf2a87c7-bae1-4eb9-8a9a-63427e6d03f8) ([full PDF](https://winprotocoldocs-bhdugrdyduf5h2e4.b02.azurefd.net/MS-RDPETXT/%5bMS-RDPETXT%5d.pdf)). Its [introduction](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/e5a5533a-9d76-49e3-a0d1-7b6362069e21) distinguishes the informative overview and examples from the normative packet and sequencing rules in sections 2 and 3. [Appendix A](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/e452d96f-aee1-46eb-b116-ad7eb77b4d78) lists Windows 11 and Windows Server 2025. The [wire version](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/6b2c4ccc-e878-4d0d-a301-c0c547cd9c1a), TSF generation, WinRT contract version, Windows build and SDK version are separate numbers.

## 1. What Microsoft describes about TSF3

### A local read path and a remote editing path

The [architecture overview](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/3ee46452-6dcb-4092-a54a-ed436b643998) and [edit buffer description](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/e671754f-653f-4cdc-a3f7-67275ba96cde) place the input method on the RDP client and the application on the RDP server. Here the client is the computer where the user types. The server runs the remote desktop.

```text
RDP client                                        RDP server
User types                                        Application owns the document
    |                                                 |
TSF3 IME host                                     Focused edit control
    | synchronous read                                |
Local edit buffer for the control                     |
    |                                                 |
Client side of text input channel <==============> Server side of channel
                      edits and keys  -------->
                document changes      <--------
                   acknowledgements in both directions
```

This is a logical data flow. The dedicated IME host runs centralized input methods. TSF maintains a local copy for each registered edit control, avoiding a round trip for a read of available text. The Remote Desktop client extension participates in transporting updates. The specification does not identify the channel as the local interprocess communication (IPC) mechanism between a Windows application and the host.

The copy can be **partial**. The [long-selection example](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/6642d23e-af68-445a-901f-5bbf8b405810) illustrates how context around each end of a selection can be available while the middle is absent. A [text-segment packet](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/c0bb26c0-62fc-4412-a85e-1ae97f43a87e) can populate or evict a range. A reader therefore needs to distinguish three cases. A range can be empty, unavailable locally, or populated with data that an application edit has since superseded. The example's page sizes do not establish a local TSF or preview limit.

### The input profile and the editor vary independently

| Wire structure | Selected flags | What they classify |
| --- | --- | --- |
| [CoreInputProfile](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/61fd7fe8-bd2f-486f-a793-9613b998c984) | `Tsf3` (`0x40000000`), `DualMode` (`0x80000000`) | First-party TSF3 input methods and first-party input methods supporting both TSF1 and TSF3. `LocalServerModern` is a separate flag. |
| [EditControlInfo](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/8dfe51d2-19a8-4f60-9a52-e9098ea59489) | `AdaptedImmControl` (`0x20000000`), `AdaptedTSF1Control` (`0x40000000`) | Adaptation of a legacy Input Method Manager control to TSF, or a TSF1 control to TSF3. The structure also describes the editor framework and settings. |

For example, `0x40000000` describes an input method in the first row and an editor adapter in the second. An input method's generation alone tells us little about the focused editor. Test native TextStores, framework controls and legacy IMM32 applications using Windows' CUAS compatibility layer for mapping legacy input to TSF separately. The flags identify adaptation paths without promising identical lock timing, composition ownership or key routing across them.

## 2. How remote editing recovers when changes cross

### The selection moves before a replacement arrives

Suppose the IME proposes replacing the current reading with **日本**. Meanwhile, the user moves the selection in the application. A replacement computed against the old selection may now edit the wrong word.

1. The client keeps its proposed edit pending until the server acknowledges it. Independently, the server tracks changes that the client has yet to acknowledge.
2. The server receives the proposed replacement with an application notification outstanding. The client receives the application update with an edit pending. These are the two local signs of a possible [collision](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/c4e85a0d-8a26-4f8c-9848-9ae8fdc3b17d).
3. In [Microsoft's selection example](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/b7b9d0f6-c659-47db-ab9a-b0453543c0c6), the application state wins. The server discards the stale operation. The client removes its speculative effects, incorporates the new selection and acknowledges the update.
4. The input method reinterprets eligible pending keys against the new state. The resulting edit can target a different range. Rolling back private speculation here requires neither application Undo nor injecting keystrokes into Windows.

The two acknowledgement directions matter. A [server reply to an edit operation](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/d8eff7b5-50b7-4057-b56f-ffcf7d971739) identifies the operation and can carry a failure code. A [client acknowledgement of a notification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/b1dbd200-b9cc-434a-ab79-2c1789d48e67) reports progress in the other direction. Treating both as a single “up to date” flag loses information about what is still in flight.

### Identical text and focus can require different recovery

Adapt [Microsoft's override example](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/70c2986b-306a-4e2e-b1cf-394de8b40690) to a form with three fields. The pending keys are **Tab, N, I**. The client learns that the second field has focus and is empty.

| How focus changed | Input still eligible for reinterpretation | Consequence |
| --- | --- | --- |
| The application processed Tab and moved from field one to field two. | N, I | Repeating Tab would incorrectly advance to field three. |
| A pointer click independently moved focus to field two. Tab is still pending. | Tab, N, I | Discarding Tab would lose an unprocessed navigation action. |

The text, selection and focused field can match in both histories. Even a fresh snapshot cannot tell the client whether to keep Tab. **A document revision can invalidate a proposal. Deciding which keys remain due also requires knowing what caused the update.**

In the ordinary override case the oldest pending key has already had its effect. Later keys remain eligible. There is a specific exception in the normative [text-change packet, section 2.2.2.36](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/61f964fd-848d-46d3-bbae-c66d6619449c). With both `override` and `noConflict` set, the client retains pending changes and skips the usual undo and replay. An unset `override` alone does not establish a collision. The protocol also has distinct messages for [focus](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/9d309f80-aaa7-4db3-b631-4b124ccd2e37), [selection](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/25c2e40f-1293-4cb8-9aca-8d138f74c7d8), [composition termination](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/593aac64-9da2-4897-8a5a-dd71c3cb5c04) and an [explicit request to undo pending keys](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/e7729afb-9235-4c14-a779-20f60629be2a).

### What “handled” and “completed” mean on the wire

[KeyPressInfo](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/32a4441b-e66c-4a70-8468-aa4e6d10d1a3) carries identifiers for keys, payload boundaries, IME operations and controls, along with replay information. It belongs to the server-to-client send-key-to-host path. Predicted key reporting uses a different path. A [key event payload](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/ee8e996b-fd84-4d17-83d6-a47c376345ca) brackets actions associated with a key. The handling decision is meaningful on the closing marker.

When outstanding edits defer processing, the server can acknowledge receipt before processing finishes. For [ordinary keys at routing stage None](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/71c8a098-0cff-4114-a294-727af919c3e9) and [key payloads](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/4c389844-7b7c-45d4-97be-d097d7feb13a), the deferred path distinguishes an immediate `Raised` from a later `Completed`. The payload rule uses **SHOULD** for the completion acknowledgement. The [focus-loss sequence](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/6a29f153-29ca-40d3-9b22-0281f60f4c89) likewise distinguishes notification and completion.

A key acknowledgement, the result of an edit operation and the text the application subsequently exposes answer different questions. None of the wire names defines the preview API's return values.

## 3. What a “TSF4” provider can see

Microsoft documents the [preview namespace](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text?view=winrt-28000) under Windows Desktop Extension SDK 10.0.26100.0 and `PreviewTextContract` v1. [KeyboardInputProcessor](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.keyboardinputprocessor?view=winrt-28000) is a **Limited Access Feature** requiring an unlock token. For Microsoft Store submission, Microsoft also describes [custom capability approval](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/app-capability-declarations#custom-capabilities) for `Microsoft.appCategory.textInputMethod_8wekyb3d8bbwe`. A positive API presence check establishes neither authorization nor a working input profile.

### Entry points and responsibilities

[TextInputService](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textinputservice?view=winrt-28000) exposes `GetForCurrentThread()`. Two factories take an input profile. For someone building a keyboard IME, the distinction between their return types is important.

| Object | Distinctive members | Design question |
| --- | --- | --- |
| [KeyboardInputProcessor](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.keyboardinputprocessor?view=winrt-28000) | `KeyEventReceived`, activation and deactivation events, `IsActive`, conversion mode | How does the IME decide whether the application should receive the key? |
| [TextInputProvider](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textinputprovider?view=winrt-28000) | [Subscriptions](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textinputservicesubscription?view=winrt-28000) with required enabled and disabled features, `TryStartDelegation`, `StopDelegation`, `InputDelegationModeChanged` | When should the provider participate? This interface has no `KeyEventReceived` member in the reviewed declarations. |

Both expose a way to create an edit session and receive notifications about focus, text box information, content, composition termination and reconversion. The factories describe what code can request once it is running. They leave open how Windows launches a particular provider, which process hosts it, how it restarts, and which transport it uses.

### From a key to an edit

1. **Identify the target.** [TextBoxInfo](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textboxinfo?view=winrt-28000) exposes an ID, input scope, application name, URL, settings and disabled features. [Settings](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textboxsettings?view=winrt-28000) include private, multiline and vertical writing modes. [Features](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textboxfeatures?view=winrt-28000) distinguish reading, writing and augmenting text. The [TextBoxId](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textboxid?view=winrt-28000) value identifies a box. We found no documented guarantee that it changes on each edit.
2. **Decide key ownership.** [KeyEventReceived](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.keyboardinputprocessor.keyeventreceived?view=winrt-26100) supplies [event arguments](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.keyeventreceivedeventargs?view=winrt-26100) with the virtual key, key status, Unicode information, source, modifier queries, a writable `Handled` and an `EditSession`. We found no separate TSF1-style test-key callback on this processor or `GetDeferral` on these arguments. The declarations leave open when Windows samples `Handled` and whether Windows can delay dispatch internally.
3. **Check the available text.** [TextEditSession](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.texteditsession?view=winrt-28000) exposes `TextBoxId`, `TextLength`, one `PopulatedRange`, `GetText` and `PopulateAsync`. It also exposes selection access, `ReplaceText`, `StartComposition` and `StartReconversion`. A single public range gives no evidence about how many regions Windows caches internally. Check what changed during an asynchronous population before using old offsets.
4. **Adjust the composition.** [TextComposition](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textcomposition?view=winrt-28000) exposes the first and selected segments, caret position, `Complete`, `CompleteUnconverted` and `CompleteFirstSegment`. A [segment](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textcompositionsegment?view=winrt-26100) exposes text, converted and unconverted forms, a range, conversion state and links to adjacent segments. These operations can express partial conversion and commitment of a Japanese phrase.
5. **Observe the outcome.** Submission has two forms below. Independently, [content change events](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textboxcontentchangedeventargs?view=winrt-28000) include the box ID, source, selection bounds and a way to query changed attributes. [TextChangeSource](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.textchangesource?view=winrt-28000) distinguishes sources including `External`, `AutoCompletion` and `Mixed`. The reviewed event supplies no public per-payload correlation ID or document revision. A source category alone cannot tell us whether Tab was already consumed.

These are capabilities grouped by task. The API pages reviewed here do not establish a mandatory call sequence, whether every key-bound session needs explicit submission, or whether a separately created session sees the same state as the event session.

### The full result vocabulary

[SubmitPayload()](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.texteditsession.submitpayload?view=winrt-28000) returns a Boolean. [SubmitPayloadAsync()](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.texteditsession.submitpayloadasync?view=winrt-28000) returns `IAsyncOperation<PayloadResult>`. The [published enum](https://learn.microsoft.com/en-us/uwp/api/windows.ui.input.preview.text.payloadresult?view=winrt-26100) and IDL give the following values. The questions in the right column are proposed tests. Assigning semantics to them from the English names would be premature.

| Value | Name | Question for an authorized provider |
| ---: | --- | --- |
| 0 | `InEditing` | Can a caller observe this as the result of a finished asynchronous call? |
| 1 | `Pending` | If returned, where can the provider observe a later decision? |
| 2 | `Completed` | Has the editor applied the change before it receives a passed key? |
| 3 | `Overridden` | Did the application replace text, act on a key, or invalidate the composition? |
| 4 | `Outrun` | Which two operations were ordered differently, and which effects remain? |
| 5 | `Rejected` | Did validation fail before any visible side effect? |
| 6 | `Canceled` | What happens to an accepted key when focus or the session ends? |

There is no state-transition diagram or general retry rule in the material reviewed. In particular, the existence of `Pending` does not prove multiple outstanding submissions are supported. We also lack a documented equivalence between `true`, `PayloadResult.Completed` and an RDP `Completed` acknowledgement.

## 4. What a TSF1 experiment tells us about the missing guarantees

[Mozc issue #821](https://github.com/google/mozc/issues/821) motivates a practical question. If a key accepts a candidate and the application also needs that key, which version of the document will the application act on?

In TSF1, [RequestEditSession](https://learn.microsoft.com/en-us/windows/win32/api/msctf/nf-msctf-itfcontext-requesteditsession) lets synchronous sessions take precedence over pending asynchronous sessions. A request can be denied. When [ITfKeystrokeMgr::KeyDown](https://learn.microsoft.com/en-us/windows/win32/api/msctf/nf-msctf-itfkeystrokemgr-keydown) reports an uneaten key, the application should process it. A TIP cannot infer from a successful queue request that the application will see the edit before handling that key.

In a hidden RichEdit control, an earlier asynchronous replacement of **にほん** with **日本** was pending. A synchronous read saw **にほん**. Reads requested with `TF_ES_ASYNCDONTCARE` or `TF_ES_ASYNC` ran after the write and saw **日本**. Once the write ran, all three modes saw **日本**. This control reproduced across ten runs. A particular TextStore's grant policy, queue capacity and message loop can affect which schedules are possible.

### Two probes, two observers

A separate x64 TSF1 prototype on Windows **26300.10251** used a private RichEdit window, medium integrity, synthetic key parameters routed through TSF, a real TIP key sink and a native keyboard processor in another process. The TIP checked the target again when it obtained edit access. The prototype varied the local policy while keeping the remote processor fixed.

- **Enter then B**. Enter accepts **日本** for **にほん**. At the next key, B, read the preceding text in the processor and independently in the editor.
- **Left alone**. Left accepts the candidate and passes through to the editor. With the caret initially at the end, the editor moves left one character and inserts a diagnostic `!`. Seeing **日!本** means Left acted on the candidate. Seeing **にほ!ん** means it acted on the reading. There is no intervening key on which to finish the edit.

| TIP policy, three runs per schedule | Processor at B | Editor at B | Left alone | Left with an earlier queued no-op |
| --- | --- | --- | --- | --- |
| Read the confirmed document, defer the write | にほん | にほん | にほ!ん | にほ!ん |
| Show the proposal to the processor, defer the write | 日本 | にほん | にほ!ん | にほ!ん |
| Permit an inline grant with `TF_ES_ASYNCDONTCARE` | 日本 | 日本 | 日!本 | にほ!ん |
| Try to finish a pending write synchronously on the next key | 日本 | 日本 | にほ!ん | にほ!ん |

The second row shows how a local copy can satisfy the processor while leaving the editor behind. The last row shows why passing the next-key test does not settle the same-key case. Even the right visible string can conceal a lost composition when the candidate was displayed beforehand.

Two simulated implementations of Boolean submission both returned `true` in six out of six Left trials each. Queue admission produced the intended text and caret in **0/6**. Verifying a synchronous write produced them in **6/6**. That strategy depends on a grant, which [a Mozc report about Word](https://github.com/google/mozc/issues/819) describes being refused. The schedules were deliberately selected to expose differences. These counts cannot tell us how often users encounter them.

### Why one result code cannot choose the recovery

Across **111 trials and 312 key-downs**, the prototype recorded **237 acknowledged payloads**, including 111 composition starts and 12 candidate displays. It borrowed the preview names for its own outcomes. All counts below describe the prototype.

| Prototype outcome | Count | What happened |
| --- | ---: | --- |
| `Completed` | 186 | The TIP observed the proposed state at the grant. |
| `Overridden` | 48 | A target check failed or the observed state differed from the proposal. |
| `Outrun` | 0 | The prototype implemented no path emitting this value. |
| `Rejected` | 3 | A second proposal arrived while a write was pending. |
| `Canceled` | 0 | Each trial drained pending work before retiring the binding. |

Of the 48 overrides, **33** left the reading visible at Left, **9** already had the intended candidate and caret, and **6** preserved an application replacement. A blanket retry could duplicate an accepted change or overwrite an application edit. Record the user's decision, the actual mutation, the current composition owner and any key the application already processed separately. These observations illustrate why a contract needs that information. They provide no measurement of the Windows preview's outcomes.

## 5. Implications for out-of-process IME design

The following are engineering recommendations inferred from the evidence. They apply even if the two Windows designs turn out to have independent histories.

| Decision | What to take from the evidence | What remains open |
| --- | --- | --- |
| Activation and IPC | Keep synchronous context reads local where feasible. Track which regions are available and which changes are still speculative. Keep conversion and heavyweight dependencies in a process the developer controls. | The TSF3 host description and the preview factories do not choose a per-session agent, COM local server, service or IPC transport for a third-party TSF1 TIP. |
| Key ordering | Measure three events independently. When did the provider decide to handle the key? When did its next read see the result? When did the editor see it? | Can a passed key wait for its own edit? Can another submission be outstanding at the same time? |
| Recovery | Track target identity, composition lifetime, proposed changes and consumed keys separately. Revalidate the target at write time. Preserve an independent application edit when causality is unknown. | Which pending keys can safely be reinterpreted after a conflict? What evidence does Windows supply to decide? |
| Privacy and trust | Limit the context copied across processes, respect disabled features, and use synthetic text for traces. Treat a new focus or privacy setting as a reason to reassess access to cached text. | Capability approval, process identity, authorization to read a given field and isolation between clients are separate questions. The reviewed interfaces do not establish the complete enforcement model. |

### Fast conversion and long-lived composition

Suppose conversion takes 20 ms. After two seconds of candidate adjustment, a page finishes loading and changes the field's spell-check setting. If its framework responds by resetting input, the user may lose the ability to adjust the candidate even though the converter has no outstanding work.

MS-RDPETXT has separate messages for [configuration updates](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/4cdac99b-25e9-4192-949f-e68351c13391) and [composition termination](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpetxt/593aac64-9da2-4897-8a5a-dd71c3cb5c04). The preview exposes `TextBoxInfoChanged` and `CompositionTerminated` separately. These distinctions make it worthwhile to record both events. They give no universal promise that a framework preserves composition after a settings change.

Meeting a 50 ms conversion budget limits the wait for one request. It cannot bound the interval over which the user needs composition to survive. Test a settings change during an idle composition separately from a change that races a pending write. Also test a text-change handler that rewrites the reading and an autocomplete action that moves the caret.

### Experiments that would change the conclusions

No live TSF3/RDP session or authorized third-party preview processor was run for this review. The following tests would add information beyond the declarations.

1. **Observe both sides of a passed key.** On an authorized preview processor, repeat Enter–B and Left alone. Delay the host's edit where supported. Record handler return, submission result, actual mutation, composition lifetime, application key dispatch and the next event's read. Compare the event's session with `CreateEditSession()`. A correct next read alongside a premature Left would rule out a shared visibility guarantee for that path.
2. **Vary the cause while holding final state fixed.** Compare Tab-driven focus with a pointer-driven move to the same field. Separately apply the proposed text from the application itself. Correlate key handling, results and host changes. Check for missing or repeated input. In an RDP experiment record the protocol flags separately from provider observations.
3. **Separate unavailable text from stale text.** Select a long range, request more context and move the selection during population. Track the text box, requested and populated ranges, selection and returned text before and after. Then repeat with a second pending edit and with focus loss.
4. **Change the editor without changing the input sequence.** Compare an instrumented TSF1 TextStore with different lock policies, RichEdit, a framework editor and an IMM32 control through CUAS where supported. Record unsupported paths explicitly. Repeat the idle composition test in each.

For each run, record the Windows build including its update revision, architecture, editor/framework version, profile, input route and whether access was authorized. Use sequence numbers and observable events so that timing differences alone cannot be mistaken for causation.

## Appendix. Reproducing the preview metadata check

On Windows build **26300.10251** the read-only check below found `PreviewTextContract` v1 present and v2 absent. All listed service, event, property and method probes returned true except `GetDeferral` on the key event arguments. This checks public metadata without activating a provider, registering a TIP or changing input settings.

Run in **Windows PowerShell 5.1**. The last two lines assume an SDK installed in the default location and can be omitted. The WinRT type syntax relies on the Windows PowerShell projection.

```powershell
$ErrorActionPreference = 'Stop'
$os = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
"Windows build $($os.CurrentBuildNumber).$($os.UBR)"
$ns = 'Windows.UI.Input.Preview.Text'
$api = [Windows.Foundation.Metadata.ApiInformation, Windows.Foundation.FoundationContract, ContentType=WindowsRuntime]
foreach ($v in 1,2) { "Contract v$v " + $api::IsApiContractPresent("$ns.PreviewTextContract", $v) }
"Service " + $api::IsTypePresent("$ns.TextInputService")
"Key event " + $api::IsEventPresent("$ns.KeyboardInputProcessor", 'KeyEventReceived')
"Handled writable " + $api::IsWriteablePropertyPresent("$ns.KeyEventReceivedEventArgs", 'Handled')
"EditSession " + $api::IsPropertyPresent("$ns.KeyEventReceivedEventArgs", 'EditSession')
"GetDeferral " + $api::IsMethodPresent("$ns.KeyEventReceivedEventArgs", 'GetDeferral')
foreach ($m in 'GetText','PopulateAsync','SubmitPayload','SubmitPayloadAsync') {
    "$m " + $api::IsMethodPresent("$ns.TextEditSession", $m)
}
Get-ChildItem 'C:\Program Files (x86)\Windows Kits\10\Include\*\winrt\windows.ui.input.preview.text.idl' |
    ForEach-Object { "$($_.Directory.Parent.Name) $($_.Length) $((Get-FileHash -LiteralPath $_.FullName).Hash)" }
```

The interface definition language (IDL) file `windows.ui.input.preview.text.idl` matched byte for byte in the two installed SDKs, `10.0.26100.0` and `10.0.28000.0`. An earlier comparison also matched the copy under `10.0.29648.0` in the [Microsoft.Windows.SDK.CPP 10.0.29648.1000-preview package](https://www.nuget.org/packages/Microsoft.Windows.SDK.CPP/10.0.29648.1000-preview). The script hashes installed copies only.

- Size in each snapshot was **38,353 bytes**.
- SHA-256 was `ce2a780d1fc50edfc099ec85678fe4a3cf2cdb12396ebe1fa9fdceae81f65aa3`.

Matching files support a claim about those declarations across these three snapshots. Scheduling, access decisions and editor behavior can still vary across Windows builds.
