## WRITEUP Secret meeting

## Description : 

Here is our meeting place for the delivery of the super secret package.
To keep it discreet, the message was hidden in a picture of Pele kissing Batman.
Decrypt the message and join me there.

![The image](images/beco-batman.jpg)

## Let's decrypt
- At first glance, you might try common steganography tools such as steghide, strings, etc. — but you’ll find nothing.
- So I decided to search for the same image online to compare them 

Let's compare them : 

1- Original
![The image](images/original.png)

2-Our image :
![The image](images/beco-batman.jpg)

They look very similar… but if you look closely at the bottom left of Pelé, you’ll notice a strange cipher.

## Identifying the Cipher

- This type of symbol-based encryption is called Pigpen Cipher (or Masonic Cipher).

- Let’s use an online Pigpen decoder to translate it

## Result

Decoded message:

Link : https://planetcalc.com/7842/

so we got it : 
![decoded image](images/image.png)

<pre>flag = TORII PORTAL</pre>

Final Answer: The secret meeting point is **TORII PORTAL**
