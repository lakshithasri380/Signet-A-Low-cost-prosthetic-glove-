
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// Initialize LCD (address 0x27 or 0x3F, check yours)
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Touch sensor pins
const int touch1 = 2;  
const int touch2 = 3;  
const int touch3 = 4;  
const int touch4 = 5;  

void setup() {
  lcd.init();
  lcd.backlight();

  pinMode(touch1, INPUT);
  pinMode(touch2, INPUT);
  pinMode(touch3, INPUT);
  pinMode(touch4, INPUT);

  lcd.setCursor(0, 0);
  lcd.print("Sign language ;)");
}

void loop() {
  bool touched = false;   // track if any sensor is touched

  lcd.setCursor(0, 1);    
  lcd.print("                "); // clear only the second row

  if (digitalRead(touch1) == LOW) {
    lcd.setCursor(0, 1);
    lcd.print("Food");
    touched = true;
  }
  else if (digitalRead(touch2) == HIGH) {
    lcd.setCursor(0, 1);
    lcd.print("Washroom");
    touched = true;
  }
  else if (digitalRead(touch3) == HIGH) {
    lcd.setCursor(0, 1);
    lcd.print("Fruit");
    touched = true;
  }
  else if (digitalRead(touch4) == HIGH) {
    lcd.setCursor(0, 1);
    lcd.print("Drink Water");
    touched = true;
  }

  // If no sensor is touched
  if (!touched) {
    lcd.setCursor(0, 1);
    lcd.print("Nothing");
  }

  delay(200); // small delay for stability
}
