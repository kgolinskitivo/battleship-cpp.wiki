Welcome to the battleship-cpp wiki!

budownie docker wywołanie z głównego katalogu
```
docker build . -t battleship
```

Jak włączyć testy:
```
kgolinski@WAR-1KGOLINS-LD:~/scrum/battleship-cpp$ docker run -it -v ${PWD}:/battleship battleship bash
root@d3b1d926d515:/# ls
battleship  bin  boot  cppunit	dev  etc  home	lib  lib64  media  mnt	opt  proc  root  run  sbin  srv  sys  tmp  usr	var
root@d3b1d926d515:/# cd /battleship/MAKE
root@d3b1d926d515:/battleship/MAKE# ls
Battleship.exe	Battleship.o  GameController.a	JUnitTransform.xslt  Program.a	Program.o  TestRunner.exe  makefile
root@d3b1d926d515:/battleship/MAKE# make TestRunner.exe
g++ -c -o GameController.o ../Battleship.GameController.Lib/GameController.cpp
g++ -c -o Ship.o ../Battleship.GameController.Lib/Ship.cpp
g++ -c -o Position.o ../Battleship.GameController.Lib/Position.cpp
g++ -c -o Letters.o ../Battleship.GameController.Lib/Letters.cpp
g++ -c -o CheckIsHitTests.o ../Battleship.GameController.Tests.CppUnit/CheckIsHitTests.cpp -I/usr/local/lib/include
g++ -c -o IsShipValidTests.o ../Battleship.GameController.Tests.CppUnit/IsShipValidTests.cpp -I/usr/local/lib/include
g++ -c -o ParsePositionTests.o ../Battleship.Ascii.Tests.CppUnit/ParsePositionTests.cpp -I/usr/local/lib/include
g++ -c -o TestRunner.o ../Battleship.GameController.Tests.CppUnit/TestRunner.cpp -I/usr/local/lib/include
g++ CheckIsHitTests.o IsShipValidTests.o ParsePositionTests.o TestRunner.o GameController.o Ship.o Position.o Letters.o Program.o -o TestRunner.exe -L/usr/local/lib/lib -lstdc++ -lcppunit -ldl
root@d3b1d926d515:/battleship/MAKE# ./TestRunner.exe 
CheckIsHitTests::ShouldHitTheShip : OK
CheckIsHitTests::ShouldNotHitTheShip : OK
CheckIsHitTests::ThrowExceptionIfShipIsNull : OK
IsShipValidTests::ShipIsValid : OK
IsShipValidTests::ShipIsNotValid : OK
ParsePositionTests::ParsePositionTest : OK

OK (6 tests)

```