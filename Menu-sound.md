 #include "pitches.h"
 
 int melody[] = {
NOTE_FS2, NOTE_AS4, NOTE_F3, NOTE_G3 ,NOTE_A2, NOTE_DS3, NOTE_E1, NOTE_D3,
NOTE_F3 , NOTE_B2, NOTE_D3, NOTE_DS3, NOTE_F3, NOTE_B2, NOTE_DS3, NOTE_D3,NOTE_C3  };
int noteDurations[] = {
3, 3, 1, 1, 2, 2, 1, 1, 9,
3, 3, 1, 1, 2, 2, 1, 1, 9};

void setup() {
// iterate over the notes of the melody:
for (int thisNote = 0; thisNote < 18; thisNote++) {


//e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
int noteDuration = 300 * noteDurations[thisNote];
tone(8, melody[thisNote],noteDuration);

//pause for the note’s duration plus 30 ms:
delay(noteDuration +30);
}
}

void loop() {
for (int thisNote = 0; thisNote < 18; thisNote++)
 {

int noteDuration = 300 * noteDurations[thisNote];
tone(8, melody[thisNote],noteDuration);

delay(noteDuration +30);
}

    
}