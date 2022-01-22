
Actions configure how Vokey interacts with your computer.
They are activated by events.

There are several types of events, which are described on this page.

## bell
- Parameters: None.
- Behaviour: A bell symbol is sent to the terminal `vokey_service` is running
in.

## execute
- Parameters: `shell_command`
- Behaviour: Whatever shell command you pass as a parameter is executed.
This allows for more complex behaviour using scripts.

## key
- Parameters: `x11_keycode`
- Behaviour: The key that has the passed X11 keycode is pressed.

## play_audio
- Parameters: `file_path`
- Behaviour: The audio file located at the given file path is played back
using `aplay`.

## print
- Parameters: `text`
- Behaviour: Print whatever text is passed into the terminal `vokey_service` is
running in and into the log file.

## speak
- Parameters: `text`
- Behaviour: Speak the passed text using a TTS engine, currently `festival`.
