#### w15 (Iteration 3, Elaboration)
* Datum:
* Version:
* Testkommando:
* Röda test:

* Kommentar:


#### w14 (Iteration 2, Inception)
* Datum: 2017-04-10
* Version: a1b8b159f77b81bbc1401b8028c3513341a46e8a
* Testkommando: `npm test` på Windows med geckodriver0_11.exe
* Röda test:
    * first page should have the same title as effectreklam.se
        * expected 'Effekt Reklambyrå AB' to equal 'Effect Reklambyrå'

* Kommentar:
Det finns än så länge bara ett test och det är inte mer än ett förslag från Peter att vi använder samma title som används på effectreklam.se. Se det som ett test av test.
Infrastrukturen är uppe så det är möjligt att fylla på med fler test.
En nuvarande brist är att man får gå in i run_tests.sh och peka om vilken webdriver-binär man vill använda beroende på vilket OS man kör testen i (#58).