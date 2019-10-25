# Speech Synthesizer 1.2

***

**NOTE:** This page references SpeechSynthesizer v.1.2 for use in the AVS SDK 1.16. See the developer portal for information on [SpeechSynthesizer 1.0](https://developer.amazon.com/docs/alexa-voice-service/speechsynthesizer.html).

***

When users make requests to Alexa, the `SpeechSynthesizer` interface returns the appropriate response as an audio binary attachment.
For instance, when a user asks Alexa, "What's the weather in Seattle?"  Alexa returns a `speak` directive to your client with the answer contained in a binary audio attachment, which your client needs to process and play.

## Version Changes

- **v.1.2** - Added `playBehavior`  to the `speak` directive.  `playBehavior` controls what happens when Alexa receives more than one `speak` directive. 

## States 

SpeechSynthesizer has the following states:  

- **PLAYING:** When Alexa speaks, SpeechSynthesizer is in the `PLAYING` state. SpeechSynthesizer transitions to the `FINISHED` state when speech playback completes.
- **FINISHED:** When Alexa finishes speaking, SpeechSynthesizer transitions to the `FINISHED` state with a `SpeechFinished` event.
- **INTERRUPTED:** When Alexa speaks, but is interrupted, SpeechSynthesizer transitions to the `INTERRUPTED` state. Interrupted events occur through use of voice, physical tap-to-talk or a `Speak` directive with a `REPLACE_ALL` `playBehavior`. This state is temporary until the next `Speak` directive starts.  

## Capabilities API  

To use SpeechSynthesizer 1.2, you must declare version `1.2` in the Capabilities API. For additional details, see [Capabilities API](../alexa-voice-service/capabilities-api.html).

**Sample Object**

<pre>
{
    "type": "AlexaInterface",
    "interface": "SpeechSynthesizer",
    "version": "1.2"
}
</pre>

## SpeechSynthesizer Context

Alexa expects a client to report `playerActivity` (state), and the `offsetInMilliseconds` (TTS offset) for the currently playing TTS with each event that requires context.

To learn more about reporting Context, see [Context Overview](../alexa-voice-service/context.html).

**Sample Message**

<pre>
{
    "header": {
        "namespace": "SpeechSynthesizer",
        "name": "SpeechState"
    },
    "payload": {
        "token": "{{STRING}}",
        "offsetInMilliseconds": {{LONG}},
        "playerActivity": "{{STRING}}"
    }
}
</pre>

**Payload Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"></colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>token</td>
    <td markdown="span">An opaque token provided in the <code> Speak </code> directive.</td>
    <td>string</td>
  </tr>
  <tr>
    <td>offsetInMilliseconds</td>
    <td>Identifies the current offset of TTS in milliseconds.</td>
    <td>long</td>
  </tr>
  <tr>
    <td>playerActivity</td>
    <td>Identifies the component state of <code>SpeechSynthesizer</code>.
    <br /><strong>Accepted Values</strong>: <code>PLAYING</code>, <code>FINISHED</code> or <code>INTERRUPTED</code>.</td>
    <td>string</td>
  </tr></tbody>
</table>
<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Player Activity</strong></th>
    <th><strong>Description</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td><code>PLAYING</code></td>
    <td>Speech is playing.</td>
  </tr>
  <tr>
    <td><code>FINISHED</code></td>
    <td>Speech finished playing.</td>
  </tr>

  <tr>
    <td><code>INTERRUPTED</code></td>
    <td>Speech is interrupted. Interrupted events occur through use of voice, physical tap-to-talk or a <code>Speak</code> directive with a <code>REPLACE_ALL</code> <code>playBehavior</code>.</td>
  </tr>
  </tbody>
</table>

## Speak Directive 

This directive is sent from AVS to your client any time a speech response from Alexa is required. In most cases, the `Speak` directive is sent in response to a user request, such as a `Recognize` event. However, a `Speak` directive may also be sent to your client to preface an action that will be taken. For instance, when a user makes a request to set a timer, in addition to receiving a `SetAlert` directive that instructs the client to set an alarm, the client also receives a `Speak` directive which notifies the user that the timer was successfully set.  

This directive is sent to your client as a multipart message: one part a JSON-formatted directive and one binary audio attachment.

**New in v1.2**

*NOTE*: In previous versions of SpeechSynthesizer, `ENQUEUE` is the default behaviour.

``playBehavior`` specifies the desired playback behavior when the product receives multiple `Speak` directives.

- **REPLACE_ALL:** When your client receives a ``Speak.playBehavior`` directive with a value of `REPLACE_ALL`:
  - You must send a ``SpeechInterrupted`` event
  - The context `playerActivity` should transition to `INTERRUPTED`.
  - The existing `speak` directives queue is removed and the new `Speak` directive is enqueued.
  - Any playing TTS should immediately stop. You should start playing the new audio from the new Speak directive and replace the current and enqueued directives.

- **ENQUEUE:** The new Speak directive is played after all previously submitted and enqueued speech directives have rendered.
- **REPLACE_ENQUEUED:** Replace all directives in the queue. This does not impact the currently playing directive.

**Sample Message**

<pre>
{
    "directive": {
        "header": {
            "namespace": "SpeechSynthesizer",
            "name": "Speak",
            "messageId": "{{STRING}}",
            "dialogRequestId": "{{STRING}}"
        },
        "payload": {
            "url": "{{STRING}}",
            "format": "{{STRING}}",
            "token": "{{STRING}}"
            "playBehavior" : "{{STRING}}"
        }
    }
}
</pre>

**Binary Audio Attachment**

Each `Speak` directive will have a corresponding binary audio attachment as one part of the multipart message. The following multipart headers will precede the binary audio attachment:  
<pre>
Content-Type: application/octet-stream
Content-ID: {{Audio Item CID}}

{{BINARY AUDIO ATTACHMENT}}
</pre>

**Header Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>messageId</td>
    <td>A unique ID used to represent a specific message.</td>
    <td>string</td>
  </tr>
  <tr>
    <td>dialogRequestId</td>
    <td>A unique ID used to correlate directives sent in response to a specific <a href="https://developer.amazon.com/public/solutions/alexa/alexa-voice-service/reference/speechrecognizer#recognize"><code>Recognize</code></a> event.</td>
    <td>string</td>
  </tr> </tbody>
</table>

**Payload Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>url</td>
    <td>A unique identifier for audio content. The URL always follows the prefix <code>cid:</code>.
    <br /><strong>Example:</strong> <code>{% raw %}cid:{{STRING}}{% endraw %}</code></td>
    <td>string</td>
  </tr>
  <tr>
    <td>format</td>
    <td>Provides the format of returned audio.
    <br /><strong>Accepted value:</strong> "AUDIO_MPEG"</td>
    <td>string</td>
  </tr>
  <tr>
    <td>token</td>
    <td>An opaque token that represents the current text-to-speech (TTS) object.</td>
    <td>string</td>
  </tr>
  <tr>
    <td>playBehavior</td>
    <td>Specifies the desired playback behavior when device receives multiple Play directives. Accepted values: <code>REPLACE_ALL</code>, <code>ENQUEUE</code> and <code>REPLACE_ENQUEUED</code>.
    <ul>
    <li> <code>REPLACE_ALL</code>: Any playing TTS should be immediately cut off, and you should immediately start playback of the TTS returned with the <code>Speak </code> directive.</li>
    <li>  <code>ENQUEUE</code>: Adds the <code>Speak</code> directive to the end of the current queue.</li>
    <li>  <code>REPLACE_ENQUEUED</code>: Replace all binary audio attachments in the queue. This does not impact the currently playing binary audio attachment.</li>
    </ul>

    </td>
    <td>string</td>
  </tr>

  </tbody>
</table>



## SpeechStarted Event 

The `SpeechStarted` event should be sent to AVS after your client processes the `Speak` directive and begins playback of synthesized speech.

**Sample Message**

<pre>
{
    "event": {
        "header": {
            "namespace": "SpeechSynthesizer",
            "name": "SpeechStarted",
            "messageId": "{{STRING}}"
        },
        "payload": {
            "token": "{{STRING}}"
        }
    }
}
</pre>

**Header Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>messageId</td>
    <td>A unique ID used to represent a specific message.</td>
    <td>string</td>
  </tr> </tbody>
</table>

**Payload Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>token</td>
    <td>The opaque token provided by the <code>Speak</code> directive.</td>
    <td>string</td>
  </tr> </tbody>
</table>

## SpeechFinished Event

The `SpeechFinished` event must be sent after your client processes a `Speak` directive and Alexa TTS is fully rendered to the user. If playback is not finished, for example a user interrupts Alexa TTS with "Alexa, stop", then `SpeechFinished` is not sent.

**Sample Message**

<pre>
{
    "event": {
        "header": {
            "namespace": "SpeechSynthesizer",
            "name": "SpeechFinished",
            "messageId": "{{STRING}}"
        },
        "payload": {
            "token": "{{STRING}}"
        }
    }
}
</pre>

**Header Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>messageId</td>
    <td>A unique ID used to represent a specific message.</td>
    <td>string</td>
  </tr> </tbody>
</table>

**Payload Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>token</td>
    <td>The opaque token provided by the <code>Speak</code> directive.</td>
    <td>string</td>
  </tr> </tbody>
</table>

## SpeechInterrupted Event

When Alexa is speaking and a user barges-in and makes a voice request, two actions should occur.
1.`SpeechSynthesizer.Speak` should transition to an `INTERRUPTED` state
2. The `SpeechInterrupted` event should be sent to Alexa.

Interrupted events occur through use of voice, physical tap-to-talk or a `Speak` directive with a `REPLACE_ALL` `playBehavior`. This state is temporary until the next `Speak` directive starts.

**Sample Message**

<pre>
{
    "event": {
        "header": {
            "namespace": "SpeechSynthesizer",
            "name": "SpeechInterrupted",
            "messageId": {{STRING}},
        },
        "payload": {
            "token": {{STRING}},
            "offsetInMilliseconds": {{LONG}}
        }
    }
}
</pre>

**Header Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>messageId</td>
    <td>A unique ID used to represent a specific message.</td>
    <td>string</td>
  </tr> </tbody>
</table>

**Payload Parameters**

<table style="width:100%"> <tbody> </tbody> <colgroup><col width="25%"> <col width="65%"> <col width="10%"> </colgroup>
  <thead>
  <tr>
    <th><strong>Parameter</strong></th>
    <th><strong>Description</strong></th>
    <th><strong>Type</strong></th>
  </tr> </thead> <tbody>
  <tr>
    <td>token</td>
    <td>The opaque token provided by the <code>Speak</code> directive.</td>
    <td>string</td>
  </tr>

  <tr>
    <td>offsetInMilliseconds</td>
    <td>Used to indicate the offset between when TTS starts, and the interruption occurs. For example, if a user interrupts Alexa 4.124 seconds after she began speaking, the value would be <code>"offsetInMilliseconds": 4124</code>.</td>
    <td>string</td>
  </tr>

  </tbody>
</table>