# How to use Morse()
Morse(x) # Will turn the text stored in variable `x` into morsecode. Using strings directly also works. Only strings work, other data types, such as int, dont.
```py
text = "Text, ha ha"
text = Morse(text)
print(text) # Will print the variable `text` translated into morse code
text.Value # Will return the un-translated value of `text`
text.MorseValue # Will return the encoded value
text.MorseDic # Will return a dictionary containing every letter, and its value in morse code
text == "Text, ha ha" # Will return `True`. It compares the un-translated text stored in the variable `text` to the other string
text.MorseValue == "Text, ha ha" # Will return `False`. It compares the encoded value stored in `text` to the other string.
```