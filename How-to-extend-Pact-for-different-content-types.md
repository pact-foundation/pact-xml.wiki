## 1. Make a differ

This must return a structure representing the differences between the expected and the actual content.

## 2. Make a diff formatter

This should accept the diff created by the differ, and turn it into a string in a human readable format.

## 3. Configure the matching with the differ and formatter

