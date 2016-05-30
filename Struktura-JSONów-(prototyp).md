### JSON od serwera do agenta  
Pomiar - rozpoczęcie, zakończenie, zmiana warunków
```c++
{"type" : "measurement",
 "status": "statusType", //statusType: start - rozpoczęcie pomiaru, stop - zakończenie pomiaru, nochange - nie zmieniaj (do zmiany parametrów na przykład)
 "id" : "id", //potrzebne przy zmianie parametrów i zatrzymaniu pomiaru
 "port" : "portNumber", //portNumber: numer portu (liczba naturalna od 0 do 65535)
 "endCondition" : "conditionType", //conditionType: kiedy kończyć pomiar - na przykład threshold - próg przesłanych danych (w kB?, MB? - do ustalenia), time - po określonym czasie (w sekundach), nocondition - pomiar aż do wysłania jsona o zakończeniu
 "endConditionValue" : "conditionValue", //wartość tego wyżej
 "alarmValue" : "alarmValue"} //alarmValue: próg przesłanych danych po którym ma zostać włączony alarm, 0 - brak alarmu
```
### JSONy od agenta do serwera
Wysłanie informacji o pomiarze - rozpoczęcie, zakończenie, alarm
```c++
{"type" : "measurementType", //results, alarm, started
 "id" : "id" //id pomiaru
 "port" : "portNumber",  
 "alarmValue" : "alarmValue",  
 "currentValue" : "currentValue", //obecna wartość mierzonego parametru
 "datetime" : "datetime"}
```