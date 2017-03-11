# Zasady pisania testów automatycznych
1. 1.testy automatyczne umieszczamy w tym samym projekcie ale w katalogu źródłowym test np. jeśli klasa testowana znajduje się w src/org/foot.Bar.java to testy w test/org/foot/BarTest.java
2. 2 Korzystamy z frameworka JUnit4
3. 3 Używamy adnotacji JUnitowych @Test, @Before, @After itd. zamiast dzidziczenia
4. 4 Każda metoda oznaczona jako test(@Test) musi być publiczna. Nazwa metody nie nie powinny zaczynać się od słowa test
5. 5. 
