Added package pl.bgora.rpn.advanced</br>
Added pl.bgora.rpn.advanced.AdvancedCalculatorFactory</br>


The advanced Calculator works with CalculationEngine, which uses strategy pattern to run.
please see:</br>
pl.bgora.rpn.advanced.operators.AbstractOperatorStrategy</br>
pl.bgora.rpn.advanced.functions.AbstractFunctionStrategy</br>

### Example 1:


```java
import pl.bgora.rpn.advanced.AdvancedCalculatorFactory;
//...
//
        pl.bgora.rpn.advanced.AdvancedCalculatorFactory advancedCalculatorFactory = new AdvancedCalculatorFactory();
        calc = advancedCalculatorFactory.createCalulator();
```
### Example 2:

Assume that you want to add a function sqrt(number), which will return The square root , You will have to extend
AbstractFunctionStrategy like this:

```java
import pl.bgora.rpn.advanced.AbstractFunctionStrategy;
//...
public class SqrtFunctionStrategy extends pl.bgora.rpn.advanced.AbstractFunctionStrategy {
    public SqrtFunctionStrategy() {
        super("sqrt", 1, RoundingMode.HALF_EVEN);
    }

    @Override
    public BigDecimal execute(String... params) {
        return java.math.BigDecimal.valueOf(Math.sqrt(x));
    }
}
```

And then you can add your function like that:

```java
import pl.bgora.rpn.advanced.CalculatorInterface;
import pl.bgora.rpn.advanced.AdvancedCalculatorFactory;
import pl.bgora.rpn.advanced.CalculatorEngine;

//...
        CalculatorInterface calc;
        AdvancedCalculatorFactory advancedCalculatorFactory = new AdvancedCalculatorFactory();
        CalculatorEngine engine = advancedCalculatorFactory.getDefaultEngine();
        engine.addFunctionStartegy(new SqrtFunctionStrategy());
        calc = advancedCalculatorFactory.createCalulator(engine);
```

### Example 3:
Assume that you want to add a function max(number, number), which will return greater value, You will have to extend
AbstractFunctionStrategy like this:

```java
import pl.bgora.rpn.advanced.AbstractFunctionStrategy;
//...
public class MaxFunctionStrategy extends AbstractFunctionStrategy {
    public MaxFunctionStrategy() {
        super("max", 2, RoundingMode.HALF_EVEN);
    }

    @Override
    public BigDecimal execute(String... params) {
        String first = params[0];
        String second = params[1];
        BigDecimal result = //do you calculation here
        return result; //result;
    }
}
```

And then you can add your function like that:

```java

import pl.bgora.rpn.advanced.CalculatorInterface;
import pl.bgora.rpn.advanced.AdvancedCalculatorFactory;
import pl.bgora.rpn.advanced.CalculatorEngine;
//...
        CalculatorInterface calc;
        AdvancedCalculatorFactory advancedCalculatorFactory = new AdvancedCalculatorFactory();
        CalculatorEngine engine = advancedCalculatorFactory.getDefaultEngine();
        engine.addFunctionStartegy(new MaxFunctionStrategy());
        calc = advancedCalculatorFactory.createCalulator(engine);
```
