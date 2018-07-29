# Usage
## Endpoints

The structure of objects and methods is as follows:

### API

- versions: https://ddragon.leagueoflegends.com/api/versions.json

### CDN

- Champion: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/champion/Aatrox.json (ChampionName.json)
- ChampionShortList: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/champion.json
- ChampionFullList: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/championFull.json
- Item: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/item.json
- Language: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/language.json
- Languages: https://ddragon.leagueoflegends.com/cdn/languages.json
- Map: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/map.json
- ProfileIcon: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/profileicon.json
- RunesReforged: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/runesReforged.json
- Sticker: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/sticker.json
- SummonerSpell: https://ddragon.leagueoflegends.com/cdn/8.14.1/data/en_US/summoner.json

### REALMS
- Realms: https://ddragon.leagueoflegends.com/realms/na.json (region.json)

## Summary of how this library works for all methods

### Any method has this parameters structure:

- The first parameter is the name/key/id of the object you are fetching (if neccesary)
- If you want a custom Locale and Version, you can put them in the second and third (first and second if the method hasn't name/key/id)
- The last parameter is always a new... interface

### The next example methods are a summary of all possibilities.

#### Get the champion Graves

```java
dataDragon.getChampion("Graves", new ChampionMethods.ChampionInterface() {
    @Override
    public void onSuccess(Champion champion) {
        System.out.println(champion.getName() + ": " + champion.getLore());
    }

    @Override
    public void onErrorCode(ErrorCode errorCode) {
        System.out.println(errorCode.toString());
    }

    @Override
    public void onIOException(IOException e) {
        System.out.println(e.getMessage());
    }
});
```

#### Get the champion Graves in Spanish with the EUW server version

```java
dataDragon.getChampion("Graves", Locale.ES_ES, Platform.EUW.getVersion(),
    new ChampionMethods.ChampionInterface() {
        @Override
        public void onSuccess(Champion champion) {
            System.out.println("\n" + champion.getName() + "\n" + champion.toJson());
        }
        @Override
        public void onErrorCode(ErrorCode errorCode) {
            System.out.println("\nchampion_errorCode: \n" + errorCode.toString());
        }
        @Override
        public void onIOException(IOException e) {
            System.out.println("\nchampion_IOException: \n" + e.getMessage());
        }
    });
```

#### Get a list of items

```java
dataDragon.getItemList(new ItemMethods.ItemListInterface() {
    @Override
    public void onSuccess(List<Item> itemList) {
        System.out.println("\nitemList: \n" + itemList.toString());
    }

    @Override
    public void onErrorCode(ErrorCode errorCode) {
        System.out.println("\nitemList: \n" + errorCode.toJson());
    }

    @Override
    public void onIOException(IOException e) {
        System.out.println("\nitemList: \n" + e.getMessage());
    }
});
```

#### Get a list of items in Spanish for the EUW server version

```java
dataDragon.getItemList(Locale.ES_ES, Platform.EUW.getVersion(), new ItemMethods.ItemListInterface() {
    @Override
    public void onSuccess(List<Item> itemList) {
        System.out.println("\nitemList: \n" + itemList.toString());
    }

    @Override
    public void onErrorCode(ErrorCode errorCode) {
        System.out.println("\nitemList: \n" + errorCode.toJson());
    }

    @Override
    public void onIOException(IOException e) {
        System.out.println("\nitemList: \n" + e.getMessage());
    }
});
```