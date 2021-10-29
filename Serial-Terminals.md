### Sending data

FluidNC reads serial data a character at a time. With some special characters like ? and CTRL+X it will act as soon as it can. We call those immediate characters. With other characters, it stores them in a buffer until it sees a line end character. This can be carriage return (CR) or line feed (LF). When it sees the line end character it processes the whole line. This can be gcode, commands or settings. 

### Immediate characters.

These get processed as soon as they are seen even if they are in the middle of a command. Example:, if you want to set the AP SSID to "Hello?world", you will have trouble. It will strip out the ?, which is the status command, send the status and then set the value to "Helloworld". See below. As soon as it saw the ?, it sent the status.

```
$AP/SSID=Hello<Idle|WPos:-26.000,-51.000,0.000|FS:0.000,0>
world
ok
$AP/SSID
$AP/SSID=Helloworld
```

There are only three immediate characters that are standard printable. This limits the problem listed above. These are ones to watch out for.

- ? - Status
- ! - Feed hold
- ~ Cycle Start (resume from feed hold)

The rest are non printing characters. They are usually sent by senders using the key code for that characters. There is a list of them in Serial.h. The character for Reset can be sent with many serial terminals with the CTRL-X.

**Note:** Immediate characters do not respond with an OK. They do not enter the buffer. You can send them at any time. We recommend about 10Hz as the max rate to send them.

### Commands, Settings and GCode

These are sent a line at a time with a line end. FluidNC will process them when it can, if the status is in the correct state. FluidNC will respond with an "ok" when it is ready to receive another command. There is a buffer for gcode lines. If you send a command for a slow , long move, it will say 'ok' right away even though the move has not finished. It can store several commands. Eventually it will need the earlier commands to complete before it will send an 'ok'. You should wait for the OK to send another command. Advanced gcode senders can internally count characters and track buffers, but that is beyond this portion of the wiki.

**Note:** If you send both a carriage return and line end (CR+LF) with the command, you will get 2 'ok's. The first is for the actual command. The second 'ok' is for the empty command between the line end characters. It is sloppy, but fine to operate this way. 

### Serial Terminal Types

There are many types of serial terminal. some are stand alone programs and some built into programs, like programming IDEs and gcode senders. Most stand alone serial terminals send characters as soon as you type it. The ones built in to other programs often have you type the characters into a text box, then click the send button and send the whole line with a line ending.

### Whole Line Terminals

The Arduino IDE serial port monitor works this way and most gcode senders work this way. If you immediate the ? character with these, you will get an 'ok'. This is because FluidNC sees this as an immediate character plus an empty command with a line end. The 'ok' is for the empty command. In most cases you cannot send special characters, like CTRL-X with these.

### Character at a Time Terminals

**Local Echo** FluidNC does not normally echo characters characters back to the send. You need to set the local echo on your terminal. This is the way Grbl and Grbl_ESP32 work. We wanted compatibility with those, so that is the default way it works. See the advanced mode below for an alternate method. 



 **Note:** Some of these do not send all characters. It might the tab key, arrow keys or CTRL-X for feature of the program and not send the character. The serial terminal built into platform.IO block a few characters.



### Advanced Terminal Mode

A good serial terminal looks like a shell terminal of an operating system. Shell terminals have some nice features we tried to emulate with FluidNC. Things like arrow up/down to scroll through the history of commands you have sent is a basic example. This requires FluidNC to echo the characters. This is non standard behavior, so you need to trigger this mode. You trigger the mode by sending one of the special editing keys. This keeps it in old Grbl mode for senders, etc.

```
## Line Editing Keys (the caret ^ symbol means hold the control key)

Left Arrow  or ^B - backward character
Right Arrow or ^F - forward character
Up Arrow    or ^P - recall previous line from history
Down Arrow  or ^N - recall next line from history
Home        or ^A - beginning of line
End         or ^E - end of line
Delete      or ^D - delete character under cursor (forward)
Backspace   or ^H - delete character backward
       ESC then b - move backward to word boundary
       ESC then f - move forward to word boundary
               ^W - delete backward to word boundary
               ^U - erase entire line
               ^K - delete rest of line after cursor and save
               ^Y - insert previously saved text from last ^K
Tab               - Completes words for commands and settings

Words are delimited by space, /, =, or comma
```



**Note:** For this to work completely, the 

The completion (tab key) feature works for flash settings and config file items

For flash settings send the $ key, optionally a few charaters and then the tab key to cycle through the matching settings. Send $S to see all of these settings 

For config file items send $, forward slash and then 



Do non immediate characters ever echo? I prefer to see them, and fluidterm echo'd reset as \<RESET\>



 



 

 