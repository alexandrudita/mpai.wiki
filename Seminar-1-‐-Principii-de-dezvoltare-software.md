#### 1️⃣ DON'T REPEAT YOURSELF (DRY)
Conform acestui principiu, ar trebui sa se evite repetarea liniilor de cod in mai multe de doua metode. 

##### 👎 Cod care incalca principiul
```
public static void creditBank(Person person) {
	expressCreditBank(person);
	normalCreditBank(person);
}
public static boolean isAvailableCreditBank(Person person) {
	return person != null && (person.getAge() > 18 && person.getAge() < 66)
			&& person.getGrossIncome() != null
			&& person.getGrossIncome() > 0;
}
public static void expressCreditBank(Person person) {

	if (isAvailableCreditBank(person) && person.calculateNetIncome() > 5000) 	{
		System.out.println("You can make an express credit bank");
	} else {
		System.out.println("You can't make credit bank");
	}
}

public static void normalCreditBank(Person person) {

	if (isAvailableCreditBank(person)
			&& (person.calculateNetIncome() > 2000 && person
					.calculateNetIncome() <= 5000)) {
		System.out.println("You can make a normal credit bank");
	} else {
		System.out.println("You can't make credit bank");
	}
}

```

❔ De ce nu este un cod DRY?

In codul de mai sus se poate observa ca metodele expresCreditBank() si normalCreditBank() au aproape aceeasi implementare, singura diferenta fiind a doua conditie din blocul if. Prin urmare, principiul DRY este incalcat. 

##### 👍 Cod care respecta principiul
```
public static void creditBank(Person person) {
	dryCreditBank(person);
}
public static boolean isAvailableCreditBank(Person person) {
	return person != null && (person.getAge() > 18 && person.getAge() < 66)
			&& person.getGrossIncome() != null
			&& person.getGrossIncome() > 0;
}


public static void dryCreditBank(Person person) {

	if (isAvailableCreditBank(person)) {
		if (person.calculateNetIncome() > 2000
				&& person.calculateNetIncome() <= 5000) {
			System.out.println("You can make a normal credit bank");
		} else {
			System.out.println("You can make an express credit bank");
		}
	} else {
		System.out.println("You can't make a credit bank");
	}
}

```

#### 2️⃣ KEEP IT SIMPLE AND STUPID (KISS)

Un principiu de design care subliniază importanța simplității în dezvoltarea software-ului și a altor sisteme. Esența acestui principiu este că majoritatea sistemelor funcționează cel mai bine dacă sunt păstrate simple, fără complexitate inutilă. Astfel, soluțiile simple sunt de preferat celor complicate.

Ideea de bază a principiului KISS:
* Un cod simplu este mai ușor de înțeles, întreținut și testat.
* Complexitatea ar trebui introdusă doar atunci când este absolut necesară.
* Proiectele și soluțiile simple au mai puține șanse să aibă bug-uri sau probleme pe termen lung.

##### 👎 Cod care incalca principiul
```
import java.util.Scanner;
import java.util.function.Function;

public class ComplexSumCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the first number: ");
        int num1 = scanner.nextInt();

        System.out.print("Enter the second number: ");
        int num2 = scanner.nextInt();

        // Define a function to add numbers, even though it's unnecessary
        Function<int[], Integer> addFunction = numbers -> {
            int result = 0;
            for (int number : numbers) {
                result += number;
            }
            return result;
        };

        int sum = addFunction.apply(new int[]{num1, num2});

        System.out.println("The sum is: " + sum);

        scanner.close();
    }
}
```
❔ De ce nu este un cod KISS?

* **Complexitate inutilă:** Adunarea numerelor este realizată printr-o funcție de tip Function care acceptă un array de numere, în loc să folosească o simplă metodă sau operație de adunare directă.
* **Exces de abstractizare:** Nu este nevoie să definim o funcție addFunction pentru o sarcină atât de simplă. Abstractizarea ar avea sens pentru ceva mai complex, dar aici adaugă doar complexitate.
* **Utilizarea unui array:** Adăugarea numerelor într-un array este complicată și nu aduce beneficii reale în contextul acesta, când avem doar două numere de adunat.

##### 👍 Cod care respecta principiul
```
import java.util.Scanner;

public class SumCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the first number: ");
        int num1 = scanner.nextInt();

        System.out.print("Enter the second number: ");
        int num2 = scanner.nextInt();

        int sum = addNumbers(num1, num2);

        System.out.println("The sum is: " + sum);
        
        scanner.close();
    }

    // Method to add two numbers
    public static int addNumbers(int a, int b) {
        return a + b;
    }
}
```
❓ De ce este un cod KISS?

* **Simplicitate:** Codul folosește o metodă pentru a aduna numerele și o altă metodă pentru a interacționa cu utilizatorul.
* **Claritate:** Fiecare metodă are un scop clar. Metoda addNumbers are un singur rol: adună două numere.
* **Extensibil:** Poți adăuga funcționalități mai complexe fără a modifica structura de bază a codului. De exemplu, poți înlocui adunarea cu o altă operație matematică dacă este necesar.

#### 3️⃣ YOU AIN'T GONNA NEED IT (YAGNI)

Un principiu în dezvoltarea software care sugerează că nu ar trebui să implementezi funcționalități sau caracteristici până când acestea nu devin absolut necesare.

Ideea de bază a principiului YAGNI:
* Concentrează-te doar pe funcționalitățile necesare pentru cerințele actuale ale proiectului, fără a anticipa sau a adăuga caracteristici suplimentare care ar putea să nu fie folosite niciodată.
* Evită dezvoltarea excesivă (over-engineering), care poate crește complexitatea și costurile de întreținere. 
* Codul rămâne mai simplu, mai clar și mai ușor de întreținut.

De ce este important YAGNI?
* Reduce timpul de dezvoltare, deoarece nu pierzi timp pe funcționalități inutile.
* Codul devine mai flexibil și mai ușor de modificat pe măsură ce apar noi cerințe.
* Scade riscul introducerii de bug-uri în codul adițional care nu are o nevoie clară.

##### 👎 Cod care incalca principiul
```
import java.util.Scanner;

public class OverEngineeredCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the first number: ");
        double num1 = scanner.nextDouble();

        System.out.print("Enter the second number: ");
        double num2 = scanner.nextDouble();

        System.out.println("Choose an operation: add, subtract, multiply, divide, power, squareRoot, log");
        String operation = scanner.next();

        double result;
        switch (operation) {
            case "add":
                result = add(num1, num2);
                break;
            case "subtract":
                result = subtract(num1, num2);
                break;
            case "multiply":
                result = multiply(num1, num2);
                break;
            case "divide":
                result = divide(num1, num2);
                break;
            case "power":
                result = power(num1, num2);
                break;
            case "squareRoot":
                result = squareRoot(num1);
                break;
            case "log":
                result = log(num1);
                break;
            default:
                System.out.println("Invalid operation.");
                return;
        }

        System.out.println("The result is: " + result);
        scanner.close();
    }

    public static double add(double a, double b) {
        return a + b;
    }

    public static double subtract(double a, double b) {
        return a - b;
    }

    public static double multiply(double a, double b) {
        return a * b;
    }

    public static double divide(double a, double b) {
        return a / b;
    }

    public static double power(double a, double b) {
        return Math.pow(a, b);
    }

    public static double squareRoot(double a) {
        return Math.sqrt(a);
    }

    public static double log(double a) {
        return Math.log(a);
    }
}
```
❔ De ce nu este un cod YAGNI?

* **Funcționalități necerute:** Să presupunem că cerința era doar de a implementa o funcție simplă de adunare. Acest cod include funcții pentru scădere, înmulțire, împărțire, putere, rădăcină pătrată și logaritm, care nu sunt necesare în acest moment.
* **Timp pierdut:** Timpul petrecut pentru a implementa aceste funcționalități suplimentare ar fi putut fi folosit pentru a îmbunătăți alte părți ale proiectului sau pentru testare.
* **Complexitate adițională:** Codul devine mai greu de întreținut și de citit, chiar dacă aceste funcții suplimentare nu sunt folosite încă.

Conform principiului YAGNI, ar fi trebuit implementată doar funcția add și adăugate celelalte funcții doar atunci când ar fi fost cerute de specificațiile proiectului.

##### 👍 Cod care respecta principiul

```
import java.util.Scanner;

public class SimpleCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the first number: ");
        double num1 = scanner.nextDouble();

        System.out.print("Enter the second number: ");
        double num2 = scanner.nextDouble();

        double sum = add(num1, num2);

        System.out.println("The sum is: " + sum);

        scanner.close();
    }

    // Method that adds two numbers
    public static double add(double a, double b) {
        return a + b;
    }
}

```

❓ De ce este un cod YAGNI?

* **Funcționalitate minimă:** Codul implementează doar ceea ce este cerut - adică adunarea a două numere. Nu adaugă alte funcții de scădere, înmulțire, împărțire etc.
* **Simplitate:** Este ușor de înțeles și de întreținut, deoarece nu include complexități inutile.
* **Flexibilitate:** Dacă în viitor apare cerința de a adăuga alte operații matematice, acestea pot fi adăugate la acel moment, dar fără a introduce acum funcționalități care poate nu vor fi folosite.

Acest cod se concentrează pe necesitățile actuale și evită adăugarea de funcționalități care ar putea să nu fie folosite, ceea ce este exact ceea ce promovează YAGNI.