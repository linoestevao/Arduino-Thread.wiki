# Wiki page for Arduino Threads

## About
I wrote this library to help people to get the things done.

Some of my projects need timed events, for example check ADC value and store in memory every 10 seconds. 


    void loop(){
    unsigned long currentMillis = millis();
 
      if(currentMillis - previousMillis >= interval) {
     
          previousMillis = currentMillis; 
          //code to run {...}

But in bigger projects, things get complicated if we have up to 10, 20 or even 100 callbacks to run, and creating hundreds of variables to store the elapsed time for each callback and maintain them get tricky and time consuming.

