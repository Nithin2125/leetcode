"# LEETCODE SOLUTIONS" 
def chatbot():
    print(" ChatBot: Hello! Type 'bye' to exit.")

    while True:
        user_input = input("You: ").lower()

        if user_input == "bye":
            print(" ChatBot: Goodbye! ")
            break

        elif "hello" in user_input:
            print("ChatBot: Hi there! ")

        elif "how are you" in user_input:
            print(" ChatBot: I'm just code, but I'm doing great!")

        elif "your name" in user_input:
            print("ChatBot: I'm your Python chatbot.")

        else:
            print("ChatBot: Sorry, I don't understand that.")

chatbot()
