Welcome to the ligrev wiki! This is simply a holding area for documentation at the moment.

# Dice order of operations
1. The parser scans for savage worlds-type wild dice. These are denoted by the format `#d#e` where the first number is the number of dice and the second is the number of sides.  
The `e` means that if you get the highest roll possible (so, with a d20, a 20), it will roll again and add the results together. This number will be wrapped in parentheses.
2. The parser then scans for 'regular' dice. These are denoted by `#d#`, same format as above. The parser will add the totals together and return the result. Note: If you need to have the letter `e` after a regular roll, toss a space in or wrap it in parentheses like so: `(1d20)e`. This number will be wrapped in parentheses.
3. The parser then scans for arrayed dice rolls. These are denoted by `#a#`. This acts similarly as above, but instead of adding the dice, it returns them separated by commas. This is intended for writing functions, and probably should be avoided by regular users. If you want to see the results individually without writing a function, just use two `#d#` statements. This number will be wrapped in parentheses.
4. The statement is then passed to [GNU bc](http://www.gnu.org/software/bc/) where it undergoes the standard maths order of operations (PEMDAS).

## Example
    2d20^2+7
    
    # 2d20 is rolled and becomes 32 (example)
    (32)^2+7
    
    # exponent run
    1024+7
    
    # add
    1031