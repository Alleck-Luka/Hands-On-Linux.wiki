
## Circuito:

<img width="3072" height="4096" alt="IMG_20260511_203407255" src="https://github.com/user-attachments/assets/a5a4bd49-1663-42ed-a96c-a142f8d8cc88" />

## Código:

```

const int ledPin = 18;
const int loops = 10;
int i = 0;

void setup() {
  Serial.begin(9600);
  // setup pin 5 as a digital output pin
  pinMode (ledPin, OUTPUT);
}
void loop() {
  while(i<loops) {
    digitalWrite (ledPin, HIGH);  // turn on the LED
    delay(2000); // wait for half a second or 500 milliseconds
    digitalWrite (ledPin, LOW); // turn off the LED
    delay(2000); // wait for half a second or 500 milliseconds  
    i++;
    Serial.println(i);
  }
}

```

## Dificuldades:

Pequeno empecilho na hora de compilar pela primeira vez

## Contribuições

Alleck dos Santos: Código e circuito
Reginaldo Castro: Código e circuito