- 所有工廠都封裝物件的創建
- 工廠模式都藉著降低應用程式對具體類別的依賴程度來促進鬆耦合
- 依賴抽象，不要依賴具體類別

## Simple Factory
簡單工廠不是一種設計模式，是一種習慣寫法。可以將用戶端與具體類別解偶。


## Factory Method
定義了一個創建物件的介面，但是它讓子類別決定想要實例化哪一個類別。工廠方法可讓一個類別將實例化的動作推遲到子類別。

```java
public class ChicagoPizzaStore extends PizzaStore {
    
    @Override
    Optional<Pizza> createPizza(String item) {
        Pizza pizza = null;
        switch (item) {
            case "cheese" ->  pizza = new ChicagoStyleCheesePizza();
            case "veggie" ->  pizza = new ChicagoStyleVeggiePizza();
            case "clam"   ->  pizza = new ChicagoStyleClamPizza();
            default -> Optional.ofNullable(pizza);
        }

        return Optional.ofNullable(pizza);
    }
}

```

依靠繼承，將物件的創見委託給子類別，由子類別實作工廠方法來建立物件。

## Abstract Factory 

相較於工廠方法，下面實作了抽象工廠(Abstract Factory)，目的是建立食材的手段。

1. 提供介面來建立產品家族。
2. 該介面讓程式碼建立產品的實際工廠解耦合

```java
public class ChicagoPizzaStore extends PizzaStore {

    @Override
    protected Pizza createPizza(String item) {
        Pizza pizza = null;
        PizzaIngredientFactory ingredientFactory = new ChicagoPizzaIngredientFactory();

        if (item.equals("cheese")) {

            pizza = new CheesePizza(ingredientFactory);
            pizza.name = "Chicago Style Cheese Pizza";

        } else if (item.equals("veggie")) {

            pizza = new VeggiePizza(ingredientFactory);
            pizza.name = "Chicago Style Veggie Pizza";

        } else if (item.equals("clam")) {

            pizza = new ClamPizza(ingredientFactory);
            pizza.name = "Chicago Style Clam Pizza";

        } else if (item.equals("pepperoni")) {

            pizza = new PepperoniPizza(ingredientFactory);
            pizza.name = "Chicago Style Pepperoni Pizza";

        }
        return pizza;
    }

}

```

抽象工廠: **提供一見面來建立相關或相依的物件家族，而不須指定具體類別。**

依靠物件組合，物件的創建是在工廠介面公開的方法裡面實作。


## Static Factory 
此方式一個缺點是無法繼層並修改建立實例方法行為。

## Spring 應用
- NumberFormat
- SimpleDateFormat
- LoggerFactory
- SqlSessionFactory
- BeanFactory
- etc.