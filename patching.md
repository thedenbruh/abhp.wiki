<pre>

PPPPP    AA    TTTTTTT  CCCC  H  H  IIIIII  NN  N  GGGGG
P   P   A  A      T     C     H  H    II    N N N  G
PPPPP   A  A      T     C     HHHH    II    N N N  G  GG
P      AAAAAA     T     C     H  H    II    N  NN  G   G
P      A    A     T     CCCC  H  H  IIIIII  N  NN  GGGGG  ... is an easy task too

So, you've decided to use abhp.php - an asset router of this project.
In the case, if you have no idea what asset router does: it brings
assets for the client to download by its request.

For your client to recieve assets in a non-local environment [aka 127.0.0.1/abhp.php] you'll 
have to acquire GameMaker 8.1 [GameMaker 8.2 fits this too].

Asset URL can be changed via client-example.gm81 -> obj_client -> Create Event ->
-> global.site variable.

That's all what you need to do. It's THAT simple. Host does NOT require URL patching
as it does not connect to nor contact with any external URLs.


* If you have personally never used GameMaker, refer to Google. I cannot help you with this.
</pre>