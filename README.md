# Szakdolgozat-forraskodja
Elektromechanikus osztófej tervezése és megépítése marógéphez 

- **Mikrovezérlő:** AVR32DB48
- **Fejlesztőkörnyezet:** Atmel Studio 7.0
- **Rendszer órajel:** 4 MHz

## Modulok

- **`display.c`** – A hétszegmenses kijelző multiplexelt vezérlése.
- **`encoder.c`** – Az enkóder bemenetének beállítása, Gray-kód dekódolása és pozíció olvasása.
- **`spi.c`** – SPI periféria beállítása a 7 szegmenses kijelző használatára.
- **`timer.c`** – Az enkóder mintavételi idejének, olvasásának és a STEP jelek generálásának beállítása.
- **`uart.c`** – UART beállítása a léptetőmotor-meghajtóval folytatott kommunikációhoz.
- **`tmc2209.c`** – Léptetőmotor-meghajtóval történő kommunikáció, regiszterek írása és olvasása.
- **`user.c`** – Felhasználói gombok és visszajelző LED-ek beállítása és kezelése.
- **`motor.c`** – Főprogram.
