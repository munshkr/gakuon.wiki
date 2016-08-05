**Warning** *This document is in constant flux. Style is inconsistent and
information is lacking.*


## Song program instructions

The following table describes each instruction in the song data table, along
with its opcode and operands (if appropriate).

| Instruction          | Length | Opcode  | Op 1  | Range      | Op 2 | Range         |
|----------------------|--------|---------|-------|------------|------|---------------|
| Note: C              | 1      | $00     |       |            |      |               |
| Note: C# / Db        | 1      | $01     |       |            |      |               |
| Note: D              | 1      | $02     |       |            |      |               |
| Note: D# / Eb        | 1      | $03     |       |            |      |               |
| Note: E              | 1      | $04     |       |            |      |               |
| Note: F              | 1      | $05     |       |            |      |               |
| Note: F# / Gb        | 1      | $06     |       |            |      |               |
| Note: G              | 1      | $07     |       |            |      |               |
| Note: G# / Ab        | 1      | $08     |       |            |      |               |
| Note: A              | 1      | $09     |       |            |      |               |
| Note: A# / Bb        | 1      | $0a     |       |            |      |               |
| Note: B              | 1      | $0b     |       |            |      |               |
| Note: Rest           | 1      | $0c     |       |            |      |               |
| Notes (len)          | 2      | $10-$1d | len   | 0..255     |      |               |
| Notes (q)            | 2      | $20-$2d | q     | 0..255     |      |               |
| Notes (len+q)        | 3      | $30-$3d | len   | 0..255     | q    | 0..255        |
| Notes (wlen)         | 3      | $50-$5d | wlen  | 0..65535   |      |               |
| Notes (wq)           | 3      | $60-$6d | wq    | 0..65535   |      |               |
| Notes (wlen+wq)      | 5      | $70-$7d | wlen  | 0..65535   | wq   | 0..65535      |
| Pattern              | 3      | $80     | pat   | (pointer)  |      |               |
| Loop Start Marker    | 2      | $81     | times | 1..255     |      |               |
| Loop End Marker      | 1      | $82     |       |            |      |               |
| Note Length          | 2      | $83     | len   | 0..255     |      |               |
| Note Length (word)   | 3      | $84     | wlen  | 0..65535   |      |               |
| Quantization Length  | 2      | $85     | q     | 0..255     |      |               |
| Quant. Length (word) | 3      | $86     | wq    | 0..65535   |      |               |
| Octave               | 2      | $87     | v     | 0..7       |      |               |
| Increase Octave      | 1      | $88     |       |            |      |               |
| Decrease Octave      | 1      | $89     |       |            |      |               |
| Transpose            | 2      | $8a     | v     | -127..128  |      |               |
| Volume               | 2      | $8b     | v     | 0..15      |      |               |
| Increase Volume      | 1      | $8c     |       |            |      |               |
| Decrease Volume      | 1      | $8d     |       |            |      |               |
| Pitch                | 2      | $8e     | v     | -127..128  |      |               |
| ADSR Envelope        | 3      | $8f     | ad    | 0..65535   | sr   | 0..65535      |
| Filter Type          | 2      | $90     | type  | 0..7       |      |               |
| Waveform             | 3      | $91     | v     | 0..15      |      |               |
| Pulse Width          | 3      | $92     | v     | 0..65535   |      |               |
| Waveform Seq         | 3      | $93     | seq   | (pointer)  |      |               |
| PWM Seq              | 3      | $94     | wseq  | (pointer)  |      |               |
| Note Seq             | 3      | $95     | seq   | (pointer)  |      |               |
| Pitch Seq            | 3      | $96     | seq   | (pointer)  |      |               |
| Absolute Pitch Seq   | 3      | $97     | wseq  | (pointer)  |      |               |
| Cutoff Frequency Seq | 3      | $98     | wseq  | (pointer)  |      |               |
| Resonance Seq        | 3      | $99     | seq   | (pointer)  |      |               |

#### Notes

* `len` operand represents the note lengths and is expressed in *frames*.

* `wlen` is the same as `len` but operand is a word instead of a byte.

* `q` and `wq` operands represents quantization length, in byte and word sizes.
  Quantization length is expressed in *frames*.

* `ad` and `sr` operands refer to SID registers for Attack-Decay and
  Sustain-Release respectively.

* `seq` and `wseq` operands are pointers to 8-bit and 16-bit sequences
  respectively (see below).


## Sequences

Similarly to song sequences, integer sequences have instructions with operands.

* `JumpMarker`: When used, player will track that position and go back there
  once sequence finishes.  This will make the sequence loop indefinitely.

* `Value`: A single value.  Operand is a byte or word for an 8-bit or 16-bit
  sequence respectively.

* `Repeat`: Repeats `val` a number of times specified by `times`.

  An MML Repeat value is converted to one or multiple `Repeat` instructions,
  unless the repeat number is lesser than 255.

* `Loop`: Generates a subsequence of values using `val` as a
  starting value and for each frame, adding `step` value to it a number of
  times specified by `times`.

  An MML Range is converted to one or multiple `LoopStep` instructions,
  depending on the number (`times`) and size (`step`) of the original range
  step.


#### 8-bit sequences

| Instruction  | Length | Opcode | Op 1  | Range  | Op 2  | Range  | Op 3 | Range     |
|--------------|--------|--------|-------|--------|-------|--------|------|-----------|
| JumpMarker   | 1      | $00    |       |        |       |        |      |           |
| Value        | 2      | $02    | val   | 0..255 |       |        |      |           |
| Repeat       | 3      | $04    | val   | 0..255 | times | 1..255 |      |           |
| Loop         | 4      | $06    | val   | 0..255 | times | 1..255 | step | -128..127 |

#### 16-bit sequences

| Instruction  | Length | Opcode | Op 1  | Range    | Op 2  | Range    | Op 3 | Range     |
|--------------|--------|--------|-------|----------|-------|----------|------|-----------|
| JumpMarker   | 1      | $08    |       |          |       |          |      |           |
| Value        | 3      | $0a    | val   | 0..65535 |       |          |      |           |
| Repeat       | 4      | $0c    | val   | 0..65535 | times | 1..255   |      |           |
| Loop         | 5      | $0e    | val   | 0..65535 | times | 1..255   | step | -128..127 |


***

## Pseudocode

General pseudocode of init and play subroutines.  Syntax is similar to Python,
but control flow idioms are written in a way that makes it easier and more
efficient to write in 6502 assembly code.

```python
def init():
    pass

def play():
    update_SID_regs()
    play_channel(0)
    play_channel(1)
    play_channel(2)

def play_channel(c)
    if finished[c]:
        return

    if playing[c]:
        qlen_c[c] -= 1
        if qlen_c[c] < 0:
            gate[c] = False

        nlen_c[c] -= 1
        if nlen_c[c] >= 0:
            play_sequences(c)
            return

        playing[c] = False

    while True:
        cmd = fetch_song_byte(c)

        if cmd == I_EOF:
            playing[c] = False
            finished[c] = True
            break
        elif cmd <= 0x80:
            play_note(cmd, c)
            break
        else:
            execute_command(cmd, c)

def play_note(cmd, c):
    if note != I_NOTE_REST:
        note = (cmd & 0xf) + 12*octave[c] + transpose[c]
        freq[c] = freq_table[note]
        gate[c] = True

    if cmd & WITH_LEN_FLAG:
        if cmd & WORD_FLAG:
            nlen_c[c] = fetch_song_byte(c) | fetch_song_byte(c) << 8
        else:
            nlen_c[c] = fetch_song_byte(c)
    else:
        nlen_c[c] = nlen[c]

    if cmd & WITH_Q_FLAG:
        if cmd & WORD_FLAG:
            qlen_c[c] = fetch_song_byte(c) | fetch_song_byte(c) << 8
        else:
            qlen_c[c] = fetch_song_byte(c)
    else:
        qlen_c[c] = qlen[c]

    reset_sequences(c)
    playing[c] = True

def execute_command(cmd, c):
    #call corresponding cmd_ function

def cmd_loop_start(c):
    loops_idx[c] += 3
    loops_ptr[loops_idx[c]] = song_ptr[c]
    loops_c[loops_idx[c]] = fetch_song_byte(c)

def cmd_loop_end(c):
    loops_c[loops_idx[c]] -= 1
    if loops_c[loops_idx[c]] == 0:
        loops_idx[c] -= 3
    else:
        song_ptr[c] = loops_ptr[loops_idx[c]]


def play_sequences(c):
    for s in sequences:
        play_sequence(c, s)

def play_sequence(c, s):
    if not seq_finished[s][c]:
        cmd = fetch_seq_byte(c, s)
        if cmd == I_EOF:
            seq_finished[s][c] = True
        elif cmd & VALUE_SEQ_FLAG:
            if cmd & WORD_SEQ_FLAG:
                value = fetch_seq_byte(c, s) | fetch_seq_byte(c, s) << 8
            else:
                value = fetch_seq_byte(c, s)
            seq_value[s][c] = value
        elif cmd & LOOP_MARKER_SEQ_FLAG:
            # TODO ...
        elif cmd & RANGE_SEQ_FLAG:
            # TODO ...
        elif cmd & REPEAT_SEQ_FLAG:
            # TODO ...
```

## Code draft

```asm
;; Param sequences: these tables are referenced by a CMD_PW or CMD_WAVE command,
;; either in a pattern or a song
pw0:   .byte SEQ_VALUE,1,SEQ_VALUE,2,SEQ_VALUE,3,SEQ_VALUE,4,SEQ_VALUE,5,$ff
pw1:   .byte SEQ_VALUE,1,SEQ_VALUE,2,$ff
wave0: .byte SEQ_VALUE,0,SEQ_VALUE,4,SEQ_VALUE,2,SEQ_VALUE,2,$ff

;; Patterns: subsequences of commands that are applied in song sequence data
pat0:
  .byte CMD_PW
  .byte <pw0, >pw0
  .byte $ff

pat1:
  .byte CMD_PW
  .byte <pw1, >pw1
  .byte CMD_WAVE
  .byte <wave0, >wave0
  .byte $ff

;; song sequence data
song:
  .byte CMD_PAT, <pat0, >pat0, $45, 4, 8, $46, 4, 8 ;, ...
```