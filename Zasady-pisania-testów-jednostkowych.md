# Zasady pisania testów automatycznych
1. testy automatyczne umieszczamy w tym samym projekcie ale w katalogu źródłowym test np. jeśli klasa testowana znajduje się w src/org/foot.Bar.java to testy w test/org/foot/BarTest.java
2. Korzystamy z frameworka JUnit4
3. Używamy adnotacji JUnitowych @Test, @Before, @After itd. zamiast dzidziczenia
4. Każda metoda oznaczona jako test(@Test) musi być publiczna. Nazwa metody nie nie powinny zaczynać się od słowa test



# Elementarz
1. Metody oznaczone jaki @BeforeClass i @AfterClass muszą być statyczne
2. Używamy asercji
   - org.junit.Assert.assertTrue(wartoscBoolean);
   - org.junit.Assert.assertSame(oczekiwana_wartosc, wartosc);
   - org.junit.Assert.**assertThat**(aktualanWartosc, matcher);
   - org.junit.Assert.assertNotNull(tes1);
   - org.junit.Assert.assertEquals(bigDecimal1, bigDecimal2);
   - org.junit.Assert.assertEquals(double1, double2, delta);
3. Aby zignorować test należy skorzystać z adnotacji **@Ignore**("nazwa komentarza")
4. Każdy test powinien być niezależny. Domyślnie kolejność wykonywania testów jest losowa. W szczególnych przypadkach można odpalić serię testów w kolejności alfabetycznie uwzględniając nazwę. W tym celu należy nad klasą dodać adnotacje **@FixMethodOrder(MethodSorters.NAME_ASCENDING)**
5. Aby pominąć określony testy w zależności od środowiska należy skorzystać z klasy **org.junit.Assume**. Klasa zawiera metodę assumeThat która przyjmuje wartość logiczną. Jeśli nie zostanie ona spełniona, test zostanie pominięty. Na serwerze CI można zdefiniować zmienną DIntegrTest np. mvn test -DIntegrTest=true w zależności od której będą odpalane testy integracyjne. Zmienną tą można pobrać w klasie testowej System.getProperty("IntegrTest")
6. CoreMatchers (org.hamcrest.CoreMatchers)
6.1. Matchers porównujące
    - equalTo np. assertThat(age, equalTo(30));
    - is np. assertThat(age, is(30));
    - not np. assertThat(age, not(equalTo(33)));, assertThat(age, is(not(33)));
6.2 Matchers łączące
    - either - którykolwiek z warunków spełniony. Łączy się z or np. assertThat(marks, either(is(100.00)).or(is(90.9)));
    - both - wszystkie warunki spełnione. Łaczy się z and. np. assertThat(marks, both(not(99.99)).and(not(60.00)));
    - anyOf - podobny do either.assertThat(marks, anyOf(is(100.00),is(1.00),is(55.00),is(88.00),is(67.8)));
    - allOf - podobny do both assertThat(marks, not(allOf(is(1.00),is(100.00), is(30.00))));
    - not
6.3 Matchers kolekcje
    - hasItem - sprawdza czy istnieje element w kolekcji np. assertThat(salary, hasItem(50.00));
    - hasItems - sprawdza czy występują elementy w kolekcji np. assertThat(salary, hasItems(50.00, 200.00));
    - hasItem - sprawdza czy istnieje elementy spełniający warunek np. assertThat(lista, CoreMatchers.hasItem(CoreMatchers.is(0)));
6.4. Matchers string
    - startsWith - sprawdza czy ciąg znaków zaczyna się od: assertThat(name, startsWith("John"));
    - endsWith - sprawdza czy ciąg znaków kończy się na: assertThat(name, endsWith("Dale"));
    - containsString - sprawdza ciąg znaków zawiera: assertThat(name, containsString("Jr"));

więcej o matchers na stronie 
http://www.mkyong.com/tutorials/junit-tutorials/
http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html
http://stackoverflow.com/questions/288861/eclipse-optimize-imports-to-include-static-imports  - organizacja importów statycznych

7. Mocki
7.1. Dummy - obiekty - atrapy które nic nie potrafią. Na tych obiektach nie wywołuje się operacji
7.2. Stub  - obiekty posiadający zaimplementowane metody/metodę na potrzebę przypadku testowego
7.3. Fake - obiekt będący instancją klasy rozszerzającą oryginalną klasę. Zazwyczaj nadpisuje metody
7.4. Mock/Spy  - Zwraca odpowiednie wartości przy jego wywoływaniu. Możliwe zliczyć liczbę wywołań oraz parametry wywołań.

8. Mock w JMockito należy tworzyć wywołując statyczną metodę org.mockito.Mockito.mock lub skorzystać z annotacji @Mock i i dodatkowo w metodzie before() wywołać: MockitoAnnotations.initMocks(this);
8.1.  Stub - w JMockito możliwe jest zdefiniowane zachowania metody stuba when(marketWatcher.getQuote(anyString())). thenReturn(uvsityCorp);
8.2.  Stub - można sprawdzić liczbę wywołań metody: verify(sampleService, atLeast(12)).add(org.mockito.Matchers.anyInt(), org.mockito.Matchers.anyInt());
8.3. Rzucaniem błędu dla metody void: doThrow(new IllegalStateException()).when(portfolio).buy(isA(Stock.class));
8.4. when(sampleService.toString()).thenReturn("test1", "test2");



