## Raspberry pi
### Verbinden
Omdat we niet direct een mini-hdmi kabel hadden moesten we op een andere manier verbinden met de pi. Het plan was om de usb poort te gebruiken als netwerkadapter. We hebben verbinding gemaakt met een seriele usb die verbonden was met de I2C pinnen van de pi, hierdoor konden we wifi activeren op de pi en zo met de pi verbinden.

### Audio delay
Bij het afspelen van de audio was er een gigantische delay. Toen we begonnen met het project speelde we mp3's af in terminal met behulp van de alsamixer. Deze moest telkens opnieuw opstarten wat voor de delay zorgden. Door in python geluid af te spelen met pygame was deze delay zo goed als weg. 

### LEDs
De leds waren op de pcb verkeerd gerout. Door het boren en herverbinden van de LEDs hebben we ze in een sunk opstelling kunnen steken in plaats van een Source opstelling wat het eerst was.

