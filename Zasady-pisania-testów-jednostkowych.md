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
5. Aby pominąć określony testy w zależności od środowiska należy skorzystać z klasy **org.junit.Assume**. Klasa zawiera metodę assumeThat która przyjmuje wartość logiczną. Jeśli nie zostanie ona spełniona, test zostanie pominięty. Na serwerze CI można zdefiniować zmienną np. mvn test -DIntegrTest=true w zależności od której będą odpalane testy integracyjne. Zmienną tą można pobrać w klasie testowej System.getProperty("IntegrTest")
