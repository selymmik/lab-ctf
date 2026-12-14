# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested:
' OR '1'='1
Why it worked:
SQL command injection. First quote closes original text field in database query so the rest of the input read as an SQL command instead of text

 1 = 1 is always true. Checks if password is blank OR if 1 = 1 is true. Since 1 = 1 is always true it allows to bypass password. 

First flag:
CTF{single_quotes_are_a_skeleton_key}
## Admin attack

Paste just the username on the empty line between the triple backticks.

```text
admin'--
```

Why it worked:
-- starts a comment. including -- in username makes the rest of the line into a comment, bypassing the password entirely
SELECT username, flag FROM users WHERE username='admin'--' AND password=''

Admin flag:
CTF{a_dash_dash_walked_past_the_password}
## Repair

What changed in ctf_target.py, and why does it stop both attacks?
? placeholders remove the opportunity for user input in the command itself as opposed to directly making your input a part of the command and therefore vulernable to sql injections.
