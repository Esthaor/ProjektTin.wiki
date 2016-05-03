## Struktura JSONów (prototyp)
### JSON od serwera do agenta  
Pomiar - rozpoczęcie, zakończenie, zmiana warunków
```c++
{"measurement": {    
    "status": "statusType", //statusType: start - rozpoczęcie pomiaru, stop - zakończenie pomiaru, nochange - nie zmieniaj (do zmiany parametrów na przykład)   
    "port" : "portNumber", //portNumber: numer portu (liczba naturalna od 0 do 65535)
    "endCondition" : "conditionType", //conditionType: kiedy kończyć pomiar - na przykład threshold - próg przesłanych danych (w kB?, MB? - do ustalenia), time - po określonym czasie (w sekundach), nocondition - pomiar aż do wysłania jsona o zakończeniu
    "endConditionValue" : "conditionValue", //wartość tego wyżej
    "alarmValue" : "alarmValue"} //alarmValue: próg przesłanych danych po którym ma zostać włączony alarm, 0 - brak alarmu  
}
```
### JSONy od agenta do serwera
Wysłanie rezultatu pomiaru
```c++
{"results" : {  
    "port" : "portNumber",  
    "alarmValue" : "alarmValue",  
    "currentValue" : "currentValue", //obecna wartość mierzonego parametru
    "datetime" : "datetime"}
}
```
Wysłanie alarmu
```c++
{"alarm" : {
    "port" : "portNumber",
    "alarmValue" : "alarmValue",
    "currentValue" : "currentValue"
    "datetime" : "datetime"}
}
```