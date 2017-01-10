These instructions for installing runestone assume that you may not be sure if you have Python installed, and that you may not be comfortable with the command line yet. That's totally fine!

##Step 0: Do you have Python already?

It's probably worth checking if you already have Python on your computer. 
 - All Mac computers come with Python 2 already installed. But you may want to update your Python to the latest version by installing as described below. 
 - Windows computers don't come with Python out of the box, but you may have installed Python for something in the past. To find out, search for "Python" in your search bar and see if something pops up. 

Either way, we think it makes sense to install Python 2.7, as described below.

##Step 1: Install Python 2.7

Go to https://www.python.org/downloads/ and click the button to download Python 2.7.xx (the last numbers don't matter). Open the downloaded file to start the installation process. The defaults are good, except....

IMPORTANT NOTE FOR WINDOWS USERS:
Choose the option to add Python to your PATH, as shown in the image below:

![](https://lh3.googleusercontent.com/gTUfbP7NazfIcMqSnMNhaRndvDZ-AVJnUofiFUsuKP6o6-XYeL8JWm9qXZlD1zPG674LTm8G5G_xZ6BgOnyYTeuOOQ_zwp9-0dpADL6Wc0tH-_wNbZs2jtz2xT8bUp7FjuEUtnArBIkYcfsP7gsggDcumODfs3GRj2Ulvme7a0qGBLxBy-uwChWaFth_hzf4Sl-U7JrSTfe4ZzgigT065VumFuSE8PeZ_XhnNJX2ijp3B8i55wCSE6ZReTOSowq48t_Pk76D5moGk_T-LGdhvtz0VB1vfAX5quPrBfng1PGQeM6xXx530xI5AtgFHk4BrwCuWezW6tK9upRHmifkJf4tvSBIDKERgb7p2Bf2ribcQ3_GSWEshvLb6BHnIlM9ce4IQDlFbL00uLplSnJtUI5_D7rcDLcBZAljcVkX_kC172-gJNkC_emPgOhtOu-pp4a3X3IP2nGPTsDzK02TLJOecpsg62dUI9S2Ze4qlJ-eU5TnjIKptODkQ9sTtMWLqxmKrzQeyyQ0gxj_eBcL3v3Ic86-HRmcLBW7vjbc41D2hmmzmXEsHk07RHiP-ZNbCaL_Ms6PounQtgouYn3dH-2vwtAbiMzr7kh56diJqpXDMHuaul8e=w622-h475-no)


##Step 2: Become friends with your terminal

Advanced users often use something called the Terminal in order to interact more efficiently with their computer. If you are working on this ebook, you are now an advanced user. 

On Macs, search for Terminal and open it.
On Windows, search for Powershell and open it.

Type whoami and press enter. The prompt will return your username!
Type pwd and press enter. The prompt will return your current location on your computer!
Type ls and press enter. All the files in the current folder will be listed!

![](https://lh3.googleusercontent.com/KhMUGNyHKmojr0ut1M9S7amYqvwYYHrzJgyTYilKOzlZrG9DOMYLoJStMY9YY8f6ASaJzIzfJ7qzD6-Dmry7vU7JorvsqWe8KrKlLdwhBBqro6DuDreZRSR-T7EHYMnB4B7zJRY_C4aJRm1kitSfkz1_7KrmDLTx5LYBoUBzzS4vKdOIHGPBbBDFSHJhAeikMpOgyfcdfVfQP2OqGf9IAnnDMQmSK2vgQyzVIO3oJ2BwS3upFHP1IK4wK0ktBvfyNNejOUNr53UqRyhT1BbmglrEaUHfRD6w95bZ-Jxi_bC99NeFTsYzQO03DUUVAr-QtVt_mdtbnWh83kdAy_ON78QAysolQ8ODE7Qif_FPKH8ClD17m7WAEvb7QCplUeHgqO73U6lHA1ZFokFIorPy2FeCXIz8I4nuWddXwVtM5u0qroo0vU3eszKGHBIn8KZoQTNZZ9mjpqPn4BGu2Q4EwOyKlCHF8Pq1RuYkXJ0cT2L62E93TVLs_OTmXPB5eOBmYncc_od_NH9dhMqwgicd6FxNzOiDk-ghgB7AKToSqOd0ZXtYWkZ_JPd8L5Qf9DG4zuIktBTGnxAQzW3jhZTW4t7OTk1VstGoMAzoCkV_qKsAMZvH_djJ=w1014-h664-no)

##Step 3: Use the terminal to install runestone

Now that you've got the hang of your terminal, we're going to use it to install runestone.

Type the following command in your terminal and press enter

`pip install runestone`

If there is a pause in the installation process when you are asked a question, you can press `y` to indicate yes.