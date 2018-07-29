## Summary of how this library works

- Check the pages of this wiki to see the structure of this library, the endpoints, the objects and the methods.
- All methods have their respective asynchronous method, for example:
    - `getChampion(...)` and `getChampionAsync(...)`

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

The above methods can be async too, just use the same method with Async at the end, for example, `getItemListAsync(...)`;