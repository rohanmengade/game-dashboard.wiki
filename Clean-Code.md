Welcome to the Clean Code wiki!

* Class Names — Classes and objects should have noun or noun phrase: GameData, UploadService 
* Method Names —Methods should have verb or verb phrase names and indicate what they does: getId(),storeGameData(file) etc. 

* A function shouldn’t have more than 3 arguments. In this code, it is 1 or 2 arguments.

`public void setId(int id) {
        this.id = id;
    }

    public String getGameName() {
        return gameName;
    }

    public void setGameName(String gameName) {
        this.gameName = gameName;
    }`
