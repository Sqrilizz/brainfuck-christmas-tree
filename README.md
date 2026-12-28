# brainfuck christmas tree

Animated ASCII Christmas tree written entirely in Brainfuck.

> Made with AI, just for fun

The only code in this repo is `tree.bf` — pure Brainfuck, about 592 KB, no other languages or dependencies.

## What it does

- 24-frame looping animation
- ANSI colors: green tree, twinkling star, blinking ornaments, brown trunk, falling snow
- `MERRY CHRISTMAS` at the bottom
- runs in the alternate screen buffer with hidden cursor, so terminal scrollback stays clean
- scene size: 46 columns x 22 rows

One frame without colors:

```text
                    \ | /                     
                   -- * --                    
                    / | \                     
                      /\              +       
                     /  \                     
        *           / o  \                    
                   / @  o \                   
                  /________\        '         
                   / +  * \        .          
     *            / o   O  \                  
                 / @   o  + \               . 
    +           / @  o  O  * \                
        '      /______________\               
                / O  *  +  o \                
      . .      / o   @  o   + \    *          
*             / o  @  o   O  * \              
             / +  *  O  o  @  o \      .      
            /____________________\            
       .   *          ||                    ' 
                      ||                      
                                              
        M E R R Y   C H R I S T M A S         
```

## Run

You need any Brainfuck interpreter, for example `bf tree.bf`.

Stop with `Ctrl+C`. If your interpreter leaves the terminal in the alternate screen or hides the cursor after stopping, run `reset`.

Requirements: terminal at least 46 columns x 22 rows, ANSI escape support. Speed depends on the interpreter (about 10-20 fps on a fast C interpreter).
