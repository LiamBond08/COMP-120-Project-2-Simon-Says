# COMP-120-Project-2-Simon-Says
A 2-colour Simon says game made for an Arduino Uno R3

By: Alireza Ahmadi Rahnamoon and Liam Bond

## Objective
The objective of Simon Says is to memorize all the previous lights in order of how they lit up, and press either the left of right button, which corresponds to the light above it, in that order.  If you fail to press the correct button or run out of time, you will have to start again.  The LED's will light up in a random order, and you will only get 3 seconds to press the correct button.

## Controls
- Left button corresponds to the green LED
- Right button corresponds to the red LED

## Sounds and Meanings
- Three Ascending buzzes = Game start.
- low buzz followed by a louder buzz, then followed by three descending buzzing sounds = Incorrect, must restart from Arduino reset button.
- medium buzz, followed by a louder buzz = Correct, moving on to the next level, which will happen 0.8 seconds after.

## Components
- 1x Arduino Uno R3
- 1x Small Breadboard
- 1x Green LED
- 1x Red LED
- 1x Piezzo
- 2x Pushbuttons
- 2x Resistors
- 13x Wires

## Circuit Diagram from Tinkercad.com
<img width="1707" height="728" alt="Simon Says Project 2 COMP120" src="https://github.com/user-attachments/assets/eb25e9b1-28e7-4f27-9496-c1f69f2c11d2" />


## Sample Run
<img width="141" height="356" alt="image" src="https://github.com/user-attachments/assets/4b009fe9-718f-4350-a056-0e1912267ee5" />

## Main functions and their roles



### playNote()

  Example:  void playNote(int frequency, in duration)
  
  Purpose: Plays a single sound on the piezo buzzer
  
  - Takes a frequency (Pitch) and duration (length)
  - Turns the buzzer on with tone().
  - Waits for the specified Duration.
  - Turns the buzzer off
  - Adds a short 50ms pause between notes.



### startSound()

  Example: void startSound()
  
  Purpose: Plays the game-start melody.
  
  - Called once the game begins.
  - Plays three notes that rise in pitch.



### successSound()

  Example: void successSound()
  
  Purpose:  Plays the level-complete sound.
  
  - Called whenever the player correctly repeats a sequence.
  - Plays a short ascending two-note melody.



### errorSound()

  Example: void errorSound()
  
  Purpose:  Plays a failure buzz.
  
  - Called whenever the player presses the wrong button or times out.
  - produces a low, unpleasant tone.



### endSound()

  Example:  void endSound()
  
  Purpose:  Plays the game-over melody.
  
  - Called after an error
  - Plays three notes that decrease in pitch.



### readButtons()

  Example:  int readbuttons()
  
  Purpose:  Checks which button is currently pressed
  
  Returns:
  - LEFT(0) if the left button is pressed
  - RIGHT(1) if the right button is pressed
  - BOTH_BUTTONS(2) if both buttons are pressed
  - NO_BUTTONS(-1) if neither buttons are pressed



### waitForButton()

  Example: int waitForButton()
  
  Purpose: Waits for player to press a button.
  
  - Gives the player up to 3 seconds
  - Debounces the button presses
  - Makes sure a button is released before accepting a new press
    
  Returns:
  - LEFT
  - RIGHT
  - BOTH_BUTTONS
  - NO_BUTTONS (timeout)



### showSequence()

  Example:  void showSequence(int sequence[], int length)
  
  Purpose:  Displays the Simon Says pattern.
  
  -  Loops through the stored sequence
  -  Turns on the appropriate LED
  -  Waits briefly
  -  Turns the LED off
  -  Prints the sequence to the Serial Monitor for debugging
      For example:
        Level 3
        L  R  L
        would flash:
        - left LED
        - Right LED
        - left LED



### checkAnswer()

  Example:  bool checkAnswer(int sequence[], int length)

  Purpose:  Checks whether the player repeats the pattern correctly
  
  Process:
  
    - Waits for each button press
    - Compares it with stored sequence
    - Returns false immediately if:  
                  - Wrong button pressed
                  - Timeout occurs
    - Returns true if the entire sequence matches



### setup()

  Example:  void setup()
  
  Purpose:  Runs once when the Arduino powers up or resets
  
  - Starts Serial communication
  - Sets LEDs and buzzer as outputs
  - Sets buttons as inputs using pull-up resistors
  - Turns LED's off
  - Seeds the random number generator



### loop()

  Example:  void loop()
  
  Purpose:  Controls the entire game

  Process:
  
    - Starts the game at Level 1.
    - Generates a new random step.
    - Shows the sequence.
    - Checks the players answer.
    - If correct, it will play the success sound and increase the level.
    - IF Incorrect, it will play failure sounds, and sets gameOver = true.
    
                  





  
