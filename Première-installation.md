1 - verifiez que node est installé. dans cmd tapez:
    ```node -v```
    la version doit être supérieur ou égal a (v12.14.1)

2- allez dans EllevenTree sur github et cliquez sur "clone or download", copiez ensuite le lien.

3- dans un dossier que vous aurez crée, ouvrez gitbash here et tapez ``git clone 'le lien que vous aurez copier'``

4- tapez ensuite la commande ``cd Ellenventree/web/``

5- puis la commande ``npm install``

6- puis ``npm install http-server -g``

7- tapez ensuite ``cd ../``

7- et pour finir ``` http-server -cors``` pour lancer le serveur local. cela va vous ouvrir une page et vous aurez juste a cliquer sur web ou bien copier ``http://127.0.0.1:8080/web/`` dans votre navigateur.