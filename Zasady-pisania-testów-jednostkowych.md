# Zasady pisania testów automatycznych
1. testy automatyczne umieszczamy w tym samym projekcie ale w katalogu źródłowym test np. jeśli klasa testowana znajduje się w src/org/foot.Bar.java to testy w test/org/foot/BarTest.java
2. Korzystamy z frameworka JUnit4
3. Używamy adnotacji JUnitowych @Test, @Before, @After itd. zamiast dzidziczenia
4. Każda metoda oznaczona jako test(@Test) musi być publiczna. Nazwa metody nie nie powinny zaczynać się od słowa test
5. `import org.junit.After;`
`import org.junit.AfterClass;`
`import org.junit.Before;`
`import org.junit.BeforeClass;`
`import org.junit.Test;`

`public class SameTest {`

	`@BeforeClass`
	`public static void beforeClas(){`
		`System.out.println("Odpalony tylko raz, przed uruchomieniem pierwszego testu");`
	`}`
	`@Before`
	`public  void before(){`
		`System.out.println("Odpalany przed każdym testem");`
	`}`
	`@Test`
	`public void someTest1(){`
		`System.out.print("Test1");`
	`}`
	
	`@Test`
	`public void someTest2(){`
		`System.out.print("Test2");`
	`}`
	
	`@After`
	`public void after(){`
		`System.out.println("Odpalany po każdym teście");`
	`}`
	
	`@AfterClass`
	`public static void afterClass(){`
		`System.out.println("Odpalany tylko raz po zakończeniu ostatniego testu");`
	`}`
	
`}`