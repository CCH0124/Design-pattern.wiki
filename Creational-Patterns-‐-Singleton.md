**建立獨一無二的且永遠只有一個實例物件**。

## 餓漢模式 - 靜態長量
1. 建構方法私有化，防止用 `new`
2. 類的內部建立對象
3. 向外暴露一個靜態的公共方法 `getInstance`

範例: `design.creatation.singleton.type1`

優缺點

優：類裝載時完成實例化，避免執行續同步問題
缺：類裝載時完成實例化，沒有達到 `Lazy Loading` 效果，如果都無使用，反而造成*記憶體的浪費*

## 餓漢模式 - 靜態代碼區塊

可以說是與靜態長量做法是相似的，只是用 `static` 區塊實現

範例: `design.creatation.singleton.type2`

## 懶漢式 - 執行續不安全

經典的實作

優缺點

- 有 `Lazy Loading` 效果，但*只能在單執行續下*
    - 多執行續下，可能會產生多實例
- 不適合在實際開發中

## 懶漢式 - 執行續安全
- 解決執行續不安全問題
- 效率低，每條執行續想獲得實例時，都得進行同步
    - 其實執行一次實例即可，後面要取得就使用 return 方式
- 不適合在實際開發中

## 懶漢式 - 執行續安全同步代碼塊
- 解決`懶漢式 - 執行續安全`問題，但不能起執行續同步作用，使得和`懶漢式 - 執行續不安全`遇到相同問題
- 不適合在實際開發中

加了 `synchronized` 鎖來確保執行續安全，`synchronized` 會影響效能，因此下面**單例重複驗證**範例修正了 `synchronized` 加鎖區塊進而改善效率。

範例: `design.creatation.singleton.type4`

## 單例雙重檢查鎖
- 進行兩次 `if` 保證執行續安全
- 實例化物件，也只有一次
- 執行續安全，延遲加載，效率高
- 實際開發中，推薦此方法

此範例也會因為 JVM 在執行*指令重排序*時發生結果為 `null` 的情況發生，因此會使用 `volatile` 進行修飾保證有序性和可見性。

```java
private static volatile Singleton instance;
```

範例: `design.creatation.singleton.type6`


## 單例靜態內部類
- 採用`類裝載`機制，保證初始化實例時只有一個執行續
- 內部類不會立即被初始化，而是需要實例化時調用才會裝載
- *類的靜態屬性只會在第一次加載類的時候初始化*
    - 保證執行續安全
- 利用靜態內部類實現延遲加載，效率高
- 推薦使用    

>`readResolve()` 用來防止被反序列化破壞；反射則使用 `boolean flag` 方式進行判別拋異常。

範例: `design.creatation.singleton.type7`

## 單例枚舉
- 能避免執行續同步問題，*並且只會加載一次*，還能防止反序列化重新創建物件
- 推薦使用

範例: `design.creatation.singleton.type8`


## 探討
單例模式可以確保一個類別只有一個實例，並且提供一個全域接觸點。

1. 類別自己管理自己的實例，這防止其它類別自行建立實例，但必須透過自己的類別來建立
2. 全域接觸點，當需要一個實例時，只要向類別提出請求，就會給你唯一實例。使用惰性方式，對大量資源來說，這一點很重要。

```java
public class Singleton {
    private static  Singleton instance;
    private Singleton() {

    }

    public static Singleton getInstance() {
        if(instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

如果 `instance` 是 `null` 表示尚未建立該 `Singleton` 實例。該 `if` 可以看做沒使用時不會建立實例，這是一種惰性(lazy)實例化。

執行緒問題，上述範例有提到，使用 `synchronized` 是一個成本很高的選擇。如果性能不是重要的點，那可以使用此方式。改善方式

1. 使用急性(eager)建立實例，而非惰性

如下，透過 static 關鍵字，在類別載入時，讓 JVM 建立唯一的單例實例。這保證是執行緒安全。

```java
private static Singleton instance = new Singleton() 
```

2. 使用雙重檢查鎖

這邊，會先檢查有沒有實例被創建，沒有，才會進行同步。因此只會在第一次的時候同步。`volatile` 關鍵字可以確保執行緒上正確處理 `instance` 物件。 

```java
    private static volatile Singleton instance;
    private Singleton() {

    }

    public static Singleton getInstance() {
        if(instance == null) {
            synchronized(Singleton.class) {
                if(instance == null) {
                    instance = new Singleton();
                }
            }   
        }
        return instance;
    }
```

## 應用場景

- 多執行緒的池
- 資料庫的連線池
- 系統環境訊息
- ServletContext

