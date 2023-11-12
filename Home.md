JAVA
1)
import java.util.*;
public class ArrayShuffler {
	public static void main(String[] args) {
		int[] array = { 1, 2, 3, 4, 5, 6, 7 };
		shuffleArray(array);
		System.out.print("Shuffled Array: ");
		for (int i = 0; i < array.length; i++) {
			System.out.print(array[i] + " ");
		}
	}

	public static void shuffleArray(int[] array) {
		int n = array.length;
		Random rand = new Random();

		for (int i = n - 1; i > 0; i--) {
			int j = rand.nextInt(i + 1);

			// Swap array[i] and array[j]
			int temp = array[i];
			array[i] = array[j];
			array[j] = temp;
		}
	}
}



================================================================================== 
2)
package news;

import java.util.*;

public class RomanToInteger {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter a Roman numeral: ");
        String romanNumeral = scanner.nextLine();

        int result = romanToInt(romanNumeral);
        System.out.println("Roman numeral " + romanNumeral + " is equivalent to " + result);

        scanner.close();
    }

    public static int romanToInt(String s) {
        Map<Character, Integer> romanValues = new HashMap<>();
        romanValues.put('I', 1);
        romanValues.put('V', 5);
        romanValues.put('X', 10);
        romanValues.put('L', 50);
        romanValues.put('C', 100);
        romanValues.put('D', 500);
        romanValues.put('M', 1000);

        int result = 0;
        int prevValue = 0;

        for (int i = s.length() - 1; i >= 0; i--) {
            char currentChar = s.charAt(i);
            int currentValue = romanValues.get(currentChar);

            if (currentValue < prevValue) {
                result -= currentValue;
            } else {
                result += currentValue;
            }

            prevValue = currentValue;
        }

        return result;
    }
}
==================================================================================
3)
import java.util.*;

public class PangramChecker {
	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in);
		System.out.print("Enter a sentence: ");
		String input = scanner.nextLine();
		scanner.close();

		boolean isPangram = checkIfPangram(input);

		if (isPangram) {
			System.out.println("The input is a pangram.");
		} else {
			System.out.println("The input is not a pangram.");
		}
	}

	public static boolean checkIfPangram(String input) {
		boolean[] alphabetPresent = new boolean[26];

		input = input.toLowerCase();

		for (int i = 0; i < input.length(); i++) {
			char c = input.charAt(i);
			if (c >= 'a' && c <= 'z') {
				alphabetPresent[c - 'a'] = true;
			}
		}

		for (boolean letterPresent : alphabetPresent) {
			if (!letterPresent) {
				return false; 
			}
		}

		return true; 
	}
}



================================================================================== 
JAVASCRIPT 
1)

<!DOCTYPE html>
<html>
<head>
    <title>Reverse Words in a Sentence</title>
</head>
<body>
    <h1>Reverse Words in a Sentence</h1>
    <input type="text" id="sentenceInput" placeholder="Enter a sentence">
    <button onclick="reverseWords()">Reverse</button>
    <p id="result"></p>
    <script>
        function reverseWords() {
            const input = document.getElementById("sentenceInput").value;
            const words = input.split(' ');

            for (let i = 0; i < words.length; i++) {
                words[i] = reverseWord(words[i]);
            }

            const reversedSentence = words.join(' ');
            document.getElementById("result").textContent = reversedSentence;
        }
        function reverseWord(word) {
            return word.split('').reverse().join('');
        }
    </script>
</body>
</html>
==================================================================================
2)
<!DOCTYPE html>
<html>
<head>
    <title>Array Sorting in Descending Order</title>
</head>
<body>
    <h1>Array Sorting in Descending Order</h1>
    <label for="userInput">Enter a list of numbers (comma-separated): </label>
    <input type="text" id="userInput">
    <button onclick="sortDescending()">Sort Array in Descending Order</button>
    <p>Original Array: <span id="originalArray"></span></p>
    <p>Sorted Array: <span id="sortedArray"></span></p>
    <script>
        function sortDescending() {
            const userInput = document.getElementById("userInput").value;
            const originalArray = userInput.split(',').map(Number);

            const sortedArray = originalArray.slice();

            sortedArray.sort(function(a, b) {
                return b - a;
            });
            document.getElementById("originalArray").textContent = originalArray.join(", ");
            document.getElementById("sortedArray").textContent = sortedArray.join(", ");
        }
    </script>
</body>
</html>
==================================================================================
HTML, CSS, JS
1)
<!DOCTYPE html>
<html>
    <title>calculator</title>
<head>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .calculator {
            width: 300px;
            margin: 0 auto;
            box-shadow: 0 0 10px #ccc;
            text-align: center;
        }
        .display-container {
            display: flex;
        }
        input[type="text"] {
            flex: 1;
            height: 54px;
            width: 217px;
            font-size: 20px;
            border: none;
        }
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
        }
        button {
            width: 100%;
            height: 60px;
            font-size: 20px;
            border: none;
            background-color: black;
            color: white;
        }

        .clear-button {
            background-color: rgb(0, 128, 111);
        }
        .one {
            background-color: gray;
        }
    </style>
</head>

<body>
    <div class="calculator">
        <div class="display-container">
            <input type="text" id="display" readonly>
            <button class="clear-button" class="btn btn-success" onclick="clearDisplay()">AC</button>
        </div>
        <div class="buttons">
            <button onclick="appendToDisplay('7')">7</button>
            <button onclick="appendToDisplay('8')">8</button>
            <button onclick="appendToDisplay('9')">9</button>
            <button class="one" onclick="appendToDisplay('+')">+</button>
            <button onclick="appendToDisplay('4')">4</button>
            <button onclick="appendToDisplay('5')">5</button>
            <button onclick="appendToDisplay('6')">6</button>
            <button class="one" onclick="appendToDisplay('-')">-</button>
            <button onclick="appendToDisplay('1')">1</button>
            <button onclick="appendToDisplay('2')">2</button>
            <button onclick="appendToDisplay('3')">3</button>
            <button class="one" onclick="appendToDisplay('/')">/</button>
            <button onclick="appendToDisplay('.')">.</button>
            <button onclick="appendToDisplay('0')">0</button>
            <button onclick="calculateResult()">=</button>
            <button class="one" onclick="appendToDisplay('*')">*</button>

        </div>
    </div>

    <script>
        function appendToDisplay(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function calculateResult() {
            try {
                document.getElementById("display").value = eval(document.getElementById("display").value);
            } catch (error) {
                document.getElementById("display").value = "Error";
            }
        }
    </script>
</body>
</html>
==================================================================================
2)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: rgb(193, 223, 250);
        }
        .survey-form {
            max-width: 400px;
            padding: 20px;
            border: 1px solid #cec0c0;
            border-radius: 5px;
            background-color: #ffffff;
        }
        label {
            display: block;
            margin-bottom: 5px;
        }
        .input-group {
            padding-top: 10px;
            display: flex;
            justify-content: space-between;
        }
        .gender-options {
            display: flex;
        }
        .gender-options label {
            margin-right: 10px;
        }
        input[type="checkbox"] {
            margin-right: 5px;
        }
        .popup {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
        }
        .popup-content {
            background-color: #ffffff;
            width: 80%;
            max-width: 500px;
            margin: 100px auto;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
            position: relative;
        }
        .close {
            position: absolute;
            top: 10px;
            right: 10px;
            font-size: 24px;
            cursor: pointer;
        }
        #survey-details {
            padding: 10px;
        }
    </style>
    <script>
        document.addEventListener("DOMContentLoaded", function () {
            document.getElementById("survey-form").addEventListener("submit", function (event) {
                event.preventDefault();

                const firstName = document.getElementById("first-name").value;
                const lastName = document.getElementById("last-name").value;
                const dob = document.getElementById("date-of-birth").value;
                const country = document.getElementById("country").value;
                const gender = Array.from(document.getElementsByName("gender"))
                    .filter(checkbox => checkbox.checked)
                    .map(checkbox => checkbox.value)
                    .join(', ');
                const profession = document.getElementById("profession").value;
                const email = document.getElementById("email").value;
                const mobile = document.getElementById("mobile").value;

                const surveyDetails = `
                    First Name: ${firstName}
                    Last Name: ${lastName}
                    Date of Birth: ${dob}
                    Country: ${country}
                    Gender: ${gender}
                    Profession: ${profession}
                    Email: ${email}
                    Mobile Number: ${mobile}`;
                document.getElementById("survey-details").textContent = surveyDetails;

                document.getElementById("popup").style.display = "block";
            });
            document.getElementById("close-popup").addEventListener("click", function () {
                document.getElementById("popup").style.display = "none";
                document.getElementById("survey-form").reset();
            });
        });
    </script>
</head>
<body>
    <div class="survey-form">
        <h2 style="text-align: center;">Survey Form</h2>
        <form id="survey-form">
            <div class="input-group">
                <div>
                    <label for="first-name">First Name:</label>
                    <input style="margin-right:5px ;" type="text" id="first-name" required>
                </div>
                <div>
                    <label for="last-name">Last Name:</label>
                    <input type="text" id="last-name" required>
                </div>
            </div>
            <div class="input-group">
                <div>
                    <label>Date of Birth:</label>
                    <input type="date" id="date-of-birth" required>
                </div>
            </div>

            <label class="input-group" for="country">Country:</label>
            <select id="country" required>
                <option value="usa">India</option>
                <option value="canada">USA</option>
                <option value="uk">UK</option>
            </select>

            <div class="input-group">
                <label>Gender:</label>
                <input type="checkbox" id="male" name="gender" value="Male">
                <label for="male">Male</label>
                <input type="checkbox" id="female" name="gender" value="Female">
                <label for="female">Female</label>
                <input type="checkbox" id="trans" name="gender" value="Trans">
                <label for="trans">Trance</label>
            </div>

            <label class="input-group" for="profession">Profession:</label>
            <input type="text" id="profession" required>
            <label class="input-group" for="email">Email:</label>
            <input type="email" id="email" required>
            <label class="input-group" for="mobile">Mobile Number:</label>
            <input type="tel" id="mobile" required>
            <br>
            <button style="margin-top: 10px;"  type="submit" id="submit-button">Submit</button>
            <button style="margin-top: 10px;"  type="reset" id="reset-button">Reset</button>
        </form>
    </div>
    <div class="popup" id="popup">
        <div class="popup-content" id="popup-content">
            <span class="close" id="close-popup">&times;</span>
            <h3>Your Survey Details:</h3>
            <div id="survey-details"></div>
        </div>
    </div>
</body>
</html>
Dear [Recipient's Name],
I'm pleased to inform you that I have successfully completed the Coding Assignment for the Associate Software Engineer position. I'm excited to discuss my work and potential contributions in the upcoming interview.
Best regards, [Your Name]

