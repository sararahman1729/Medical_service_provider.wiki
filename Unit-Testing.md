# unittest — Unit testing framework
[Python Unit test module](https://docs.python.org/3/library/unittest.html)

# Overview
The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports some important concepts in an object-oriented way:

# Test fixture
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

# Test case
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.
# Test suite
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.
# Test runner
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.
# Basic Example
The unittest module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.

Here is a short script to test three-string methods:
`import unittest

class TestStringMethods(unittest.TestCase):

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')

    def test_isupper(self):
        self.assertTrue('FOO'.isupper())
        self.assertFalse('Foo'.isupper())

    def test_split(self):
        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])
        # check that s.split fails when the separator is not a string
        with self.assertRaises(TypeError):
            s.split(2)

if __name__ == '__main__':
    unittest.main()`

# Usage
Import unittest
Test name must start with test_
From terminal run command: python file_name.py

# Testing these methods:
`def add(x, y):
    return x + y


def subtract(x, y):
    return x - y


def multiply(x, y):
    return x * y


def divide(x, y):
    if y == 0:
        raise ValueError('Can not divide by zero!')
    return x / y`

# Test Class
`import unittest
import calc


class TestCalc(unittest.TestCase):

    def test_add(self):
        self.assertEqual(calc.add(10, 20), 30)
        self.assertEqual(calc.add(-5, 15), 10)

    def test_subtract(self):
        self.assertEqual(calc.subtract(50, 30), 20)
        self.assertEqual(calc.subtract(5, 15), -10)

    def test_multiply(self):
        self.assertEqual(calc.multiply(10, 20), 200)
        self.assertEqual(calc.multiply(3, -9), -27)

    def test_divide(self):
        self.assertEqual(calc.divide(50, 10), 5)
        self.assertEqual(calc.divide(28, 4), 7)


if __name__ == '__main__':
    unittest.main()
`

# Bot Code (medical_bot.py)
`# medical_bot.py
import discord

# Create an intents object with the required intents
intents = discord.Intents.default()
intents.message_content = True  # Enable the intent to read message content

# Create the client with the intents object
client = discord.Client(intents=intents)

# Common diseases and their treatments
disease_info = {
    "flu": {
        "symptoms": ["fever", "cough", "sore throat", "muscle aches", "fatigue"],
        "treatment": "Rest, stay hydrated, and take over-the-counter medicines such as acetaminophen or ibuprofen.",
        "medicines": ["Tylenol (acetaminophen)", "Advil (ibuprofen)"]
    },
    "migraine": {
        "symptoms": ["headache", "nausea", "sensitivity to light", "sensitivity to sound"],
        "treatment": "Rest in a dark, quiet room and take prescribed migraine medications.",
        "medicines": ["Excedrin Migraine", "Imitrex (sumatriptan)"]
    },
    "common cold": {
        "symptoms": ["runny nose", "sneezing", "cough", "sore throat"],
        "treatment": "Rest, stay hydrated, and take over-the-counter medicines to relieve symptoms.",
        "medicines": ["Sudafed (pseudoephedrine)", "Robitussin (guaifenesin)"]
    },
    "stomach flu": {
        "symptoms": ["nausea", "vomiting", "diarrhea", "stomach cramps"],
        "treatment": "Rest, stay hydrated, and take over-the-counter medicines to relieve symptoms.",
        "medicines": ["Pepto-Bismol", "Imodium (loperamide)"]
    },
    "allergies": {
        "symptoms": ["sneezing", "itchy eyes", "runny nose", "congestion"],
        "treatment": "Avoid allergens and take over-the-counter antihistamines.",
        "medicines": ["Claritin (loratadine)", "Zyrtec (cetirizine)"]
    }
}

def assess_symptoms(symptoms):
    symptoms_list = [symptom.strip() for symptom in symptoms.lower().split(",")]
    for disease, info in disease_info.items():
        if all(symptom in info["symptoms"] for symptom in symptoms_list):
            return disease, info
    return None, None

# Event for when the bot is ready
@client.event
async def on_ready():
    print(f'We have logged in as {client.user}')

# Event for handling messages
@client.event
async def on_message(message):
    if message.author == client.user:
        return

    if message.content.startswith('!hello'):
        await message.channel.send('Hello! 👋 How can I assist you today? For a list of commands, type `!help`.')

    elif message.content.startswith('!help'):
        help_message = (
            "**🤖 Here are the commands you can use:**\n"
            "`!hello` - Receive a friendly greeting from the bot.\n"
            "`!symptoms [description]` - Assess symptoms (e.g., `!symptoms fever, cough, sore throat`)\n"
        )
        await message.channel.send(help_message)

    elif message.content.startswith('!symptoms'):
        symptoms = message.content[len('!symptoms '):].strip()
        if symptoms:
            disease, info = assess_symptoms(symptoms)
            if disease:
                response = (
                    f"Based on your symptoms, you might have **{disease}**.\n\n"
                    f"**Treatment:** {info['treatment']}\n"
                    f"**Common Medicines:** {', '.join(info['medicines'])}\n\n"
                    "If symptoms persist, please consult a healthcare provider."
                )
            else:
                response = (
                    "Your symptoms do not match any common diseases in our database. "
                    "Please consult a healthcare provider for a more accurate diagnosis."
                )
        else:
            response = (
                "Please provide a list of symptoms separated by commas. "
                "Example: `!symptoms fever, cough, sore throat`"
            )
        await message.channel.send(response)

# Run the bot with your token
client.run('YOUR_DISCORD_BOT_TOKEN')
`
# Unit Test (test_medical_bot.py)
`# test_medical_bot.py
import unittest
from medical_bot import assess_symptoms

class TestMedicalBot(unittest.TestCase):

    def test_assess_symptoms_flu(self):
        self.assertEqual(assess_symptoms("fever, cough, sore throat")[0], "flu")
        self.assertEqual(assess_symptoms("muscle aches, fatigue")[0], "flu")

    def test_assess_symptoms_migraine(self):
        self.assertEqual(assess_symptoms("headache, nausea, sensitivity to light")[0], "migraine")
        self.assertEqual(assess_symptoms("sensitivity to sound")[0], "migraine")

    def test_assess_symptoms_common_cold(self):
        self.assertEqual(assess_symptoms("runny nose, sneezing, cough")[0], "common cold")
        self.assertEqual(assess_symptoms("sore throat")[0], "common cold")

    def test_assess_symptoms_stomach_flu(self):
        self.assertEqual(assess_symptoms("nausea, vomiting, diarrhea")[0], "stomach flu")
        self.assertEqual(assess_symptoms("stomach cramps")[0], "stomach flu")

    def test_assess_symptoms_allergies(self):
        self.assertEqual(assess_symptoms("sneezing, itchy eyes, runny nose")[0], "allergies")
        self.assertEqual(assess_symptoms("congestion")[0], "allergies")

    def test_assess_symptoms_no_match(self):
        self.assertIsNone(assess_symptoms("unknown symptom")[0])
        self.assertIsNone(assess_symptoms("")[0])

if __name__ == '__main__':
    unittest.main()
`