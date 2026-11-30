---
url: /mod/telegram/send.md
---
# x telegram send

Send messages using a Telegram group bot (equivalent to `x telegram bot send`)

## Examples

Send text type messages to Telegram group

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Send text type messages to Telegram channel

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Send text message and save it to the data file

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

Send a.png images to Telegram group

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x telegram send --text](#x-telegram-send-text) | Send a text message |
| [x telegram send --raw](#x-telegram-send-raw) | send raw json |
| [x telegram send --contact](#x-telegram-send-contact) | Send phone contact |
| [x telegram send --dice](#x-telegram-send-dice) | Send an animated emoji that displays random values |
| [x telegram send --location](#x-telegram-send-location) | Send location |
| [x telegram send --venue](#x-telegram-send-venue) | Send a map location with a description of the venue |
| [x telegram send --poll](#x-telegram-send-poll) | Send a poll message |
| [x telegram send --stop_poll](#x-telegram-send-stop-poll) | Stop a poll |
| [x telegram send --image](#x-telegram-send-image) | Send an image message |
| [x telegram send --file](#x-telegram-send-file) | Send a general file message |
| [x telegram send --video_note](#x-telegram-send-video-note) | Send a video note message |
| [x telegram send --video](#x-telegram-send-video) | Send a video message |
| [x telegram send --audio](#x-telegram-send-audio) | Send an audio message |
| [x telegram send --voice](#x-telegram-send-voice) | Send a voice message |
| [x telegram send --animation](#x-telegram-send-animation) | Send a animation message (GIF or H.264/MPEG-4 AVC video without sound) |


### x telegram send --text

Send a text message


- **Examples**:

Send text type messages to Telegram group

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Send text type messages to Telegram group

```sh
x telegram send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

Send text type messages to Telegram channel

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Send text message and save it to the data file

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Usage**:

```sh
x telegram send --text [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Message content in Markdown text |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--pipe`, `-p` | Specify to get pipe content |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Record sent message content to the data file |


### x telegram send --raw

send raw json


- **Examples**:

Send text type messages to Telegram group

```sh
x telegram send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Usage**:

```sh
x telegram send --raw [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The original JSON message content that was sent. You can read JSON data from standard input using "-" |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--msg_type` | Provide message type |
| `--token` | The token used by the specified group of bots to send messages |


### x telegram send --contact

Send phone contact


- **Examples**:

Send phone contact to Telegram group

```sh
x telegram send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Usage**:

```sh
x telegram send --contact [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--phone_number` | Contact's phone number |
| `--first_name` | Contact's first name |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Record sent message content to the data file |


### x telegram send --dice

Send an animated emoji that displays random values


- **Examples**:

Send an animated emoji that displays random values

```sh
x telegram send --dice --chatid "-967810017"
```

- **Usage**:

```sh
x telegram send --dice [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |


### x telegram send --location

Send location


- **Examples**:

Send a map location with latitude 52 and longitude 53 to the Telegram group

```sh
x telegram send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Usage**:

```sh
x telegram send --location [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--latitude` | Latitude of the location |
| `--longitude` | Longitude of the location |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Record sent message content to the data file |


### x telegram send --venue

Send a map location with a description of the venue


- **Examples**:

Send location with place description to Telegram group

```sh
x telegram send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Usage**:

```sh
x telegram send --venue [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--title` | Name of the venue |
| `--address` | Address of the venue |
| `--latitude` | Latitude of the location |
| `--longitude` | Longitude of the location |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |


### x telegram send --poll

Send a poll message


- **Examples**:

Send a poll to a Telegram group

```sh
x telegram send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Usage**:

```sh
x telegram send --poll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--question` | Poll question, 1-300 characters |
| `--options` | A list of 2-10 answer options |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Record sent message content to the data file |


### x telegram send --stop_poll

Stop a poll


- **Usage**:

```sh
x telegram send --stop_poll [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--message_id` | Identifier of the original message with the poll |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |


### x telegram send --image

Send an image message


- **Examples**:

Send a.png images to Telegram group

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

- **Usage**:

```sh
x telegram send --image [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | File path |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Save a local copy of the file, and record its path to the data file |


### x telegram send --file

Send a general file message


- **Examples**:

Send a.txt file to Telegram group

```sh
x telegram send --file --chatid "-967810017" --file_path ./a.txt
```

Send file and save it to the data file

```sh
x telegram send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Usage**:

```sh
x telegram send --file [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | File path |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Save a local copy of the file, and record its path to the data file |


### x telegram send --video_note

Send a video note message


- **Examples**:

Send a.mp4 video note to Telegram group

```sh
x telegram send --video_note --chatid "-967810017" --file_path ./a.mp4
```

Send video note and save it to the data file

```sh
x telegram send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram send --video_note [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | File path |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Save a local copy of the file, and record its path to the data file |


### x telegram send --video

Send a video message


- **Examples**:

Send a.mp4 video to Telegram group

```sh
x telegram send --video --chatid "-967810017" --file_path ./a.mp4
```

Send video and save it to the data file

```sh
x telegram send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram send --video [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | File path |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Save a local copy of the file, and record its path to the data file |


### x telegram send --audio

Send an audio message


- **Examples**:

Send a.mp4 audio to Telegram group

```sh
x telegram send --audio --chatid "-967810017" --file_path ./a.mp4
```

Send audio and save it to the data file

```sh
x telegram send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram send --audio [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | File path |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Save a local copy of the file, and record its path to the data file |


### x telegram send --voice

Send a voice message


- **Examples**:

Send a.mp4 voice to Telegram group

```sh
x telegram send voice --chatid "-967810017" --file_path ./a.mp4
```

Send voice and save it to the data file

```sh
x telegram send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Usage**:

```sh
x telegram send --voice [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | File path |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Save a local copy of the file, and record its path to the data file |


### x telegram send --animation

Send a animation message (GIF or H.264/MPEG-4 AVC video without sound)


- **Examples**:

Send a.gif animation file to Telegram group

```sh
x telegram send --animation --chatid "-967810017" --file_path ./a.gif
```

Send animation and save it to the data file

```sh
x telegram send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Usage**:

```sh
x telegram send --animation [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--file_path` | File path |
| `--chatid` | Unique identifier for the target chat or username of the target channel (in the format @channelusername) |
| `--token` | The token used by the specified group of bots to send messages |
| `--fp` | Save a local copy of the file, and record its path to the data file |
