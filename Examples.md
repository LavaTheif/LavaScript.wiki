# Example code

## Fizz Buzz

```
/*Fizz Buzz by LavaTheif*/
func fizzBuzz(limit){
    for(i=1;i<=limit;i++){
        s="";
        if(0 == i%3){
            s+="Fizz ";
        }
        if(0 == i%5){
            s+="Buzz ";
        }
        if(s==""){
            s=i;
        }
        System.log(s);
    }
}

fizzBuzz(15);
```