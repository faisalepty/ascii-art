# Mapper
## The Mapper function reads the ASCII art from standard.txt and prints it into a map
### Reads the font file line by line
Groups every 8 lines into one ASCII-art character

Assigns each group to a character (rune), starting from the space character ' ' (ASCII 32)

Stores the result in a map where:
 Key: a character (rune)

Value: a slice of strings representing that character’s ASCII art

At the end, it returns a map that allows the program to quickly retrieve the ASCII-art.