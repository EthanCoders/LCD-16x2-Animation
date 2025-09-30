# LCD-16x2-Animation

Connections:

#define RS 12
#define E  11
#define DB4 5
#define DB5 4
#define DB6 3
#define DB7 2

Code:
#define RS 12
#define E  11
#define DB4 5
#define DB5 4
#define DB6 3
#define DB7 2

#define LCD_CLEAR 0x01
#define LCD_HOME 0x02
#define LCD_ENTRY_MODE 0x04
#define LCD_DISPLAY_CTRL 0x08
#define LCD_CURSOR_SHIFT 0x10
#define LCD_FUNCTION_SET 0x20
#define LCD_SET_CGRAM_ADDR 0x40
#define LCD_SET_DDRAM_ADDR 0x80

void setup() {
  pinMode(RS, OUTPUT);
  pinMode(E, OUTPUT);
  pinMode(DB4, OUTPUT);
  pinMode(DB5, OUTPUT);
  pinMode(DB6, OUTPUT);
  pinMode(DB7, OUTPUT);
  
  initLCD();
}

void loop() {
  scrollText("PUTANG INA MO! ");
}

void sendByte(uint8_t data, bool isData) {
  digitalWrite(RS, isData);  // RS = 1 for data, 0 for command
  digitalWrite(E, LOW);  // Set E low
  
  // Send the high nibble
  digitalWrite(DB4, (data >> 4) & 0x01);
  digitalWrite(DB5, (data >> 5) & 0x01);
  digitalWrite(DB6, (data >> 6) & 0x01);
  digitalWrite(DB7, (data >> 7) & 0x01);
  
  // Pulse E
  digitalWrite(E, HIGH);
  delayMicroseconds(1);
  digitalWrite(E, LOW);
  
  // Send the low nibble
  digitalWrite(DB4, data & 0x01);
  digitalWrite(DB5, (data >> 1) & 0x01);
  digitalWrite(DB6, (data >> 2) & 0x01);
  digitalWrite(DB7, (data >> 3) & 0x01);
  
  // Pulse E
  digitalWrite(E, HIGH);
  delayMicroseconds(1);
  digitalWrite(E, LOW);
  
  delayMicroseconds(40);  // Wait for the LCD to process the command/data
}

// Initialize the LCD
void initLCD() {
  delay(50);  // Wait for the LCD to power up
  
  // Set 8-bit mode, then switch to 4-bit mode
  sendByte(0x33, LOW);  // Set to 8-bit mode
  sendByte(0x32, LOW);  // Set to 4-bit mode
  
  // Configure the LCD (4-bit, 2 lines, 5x8 matrix)
  sendByte(LCD_FUNCTION_SET | 0x02, LOW);  
  
  // Turn on display, disable cursor, no blinking
  sendByte(LCD_DISPLAY_CTRL | 0x04, LOW);
  
  // Clear the screen
  sendByte(LCD_CLEAR, LOW);
  delay(20);  // Wait for clear to complete
  
  // Set entry mode (increment cursor, no display shift)
  sendByte(LCD_ENTRY_MODE | 0x06, LOW);
}

// Display text on the LCD
void displayText(const char* text) {
  while (*text) {
    sendByte(*text, HIGH);  // Send each character as data
    text++;
  }
}

// Clear the LCD screen
void clearLCD() {
  sendByte(LCD_CLEAR, LOW);
  delay(20);  // Wait for clear to complete
}

// Scroll text across the screen
void scrollText(const char* text) {
  int textLength = strlen(text);
  int screenWidth = 16;  // 16 characters wide for a 16x2 LCD
  
  for (int i = 0; i < textLength + screenWidth; i++) {
    clearLCD();  // Clear the screen for each update
    
    // Display the portion of the text to the screen
    for (int j = 0; j < screenWidth; j++) {
      int index = (i + j) % textLength;
      sendByte(text[index], HIGH);
    }
    
    delay(300);  // Adjust speed of scrolling
  }
}
