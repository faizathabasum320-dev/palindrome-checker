# palindrome-checker
Checks if a word or phrase reads the same backward
text = input("Enter text: ").lower().replace(" ", "")
print("Palindrome!" if text == text[::-1] else "Not a palindrome.")
