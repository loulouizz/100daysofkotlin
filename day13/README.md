#13/100

Today I did some exercises about scope functions. Understood better but still want to practice more
'
Exercise 1 - Rewrite the .getPriceInEuros() function as a single-expression
function that uses safe call operators ?. and the let scope function.:

```
data class ProductInfo(val priceInDollars: Double?)


class Product {
    fun getProductInfo(): ProductInfo? {
        return ProductInfo(100.0)
    }
}

// Rewrite this function
fun Product.getPriceInEuros(): Double? {
    val info = getProductInfo()
    if (info == null) return null
    val price = info.priceInDollars
    if (price == null) return null
    return convertToEuros(price)
}

fun convertToEuros(dollars: Double): Double {
    return dollars * 0.85
}

fun main() {
    val product = Product()
    val priceInEuros = product.getPriceInEuros()

    if (priceInEuros != null) {
        println("Price in Euros: €$priceInEuros")
        // Price in Euros: €85.0
    } else {
        println("Price information is not available.")
    }
}
```

My resolution:

```
// Rewrite this function
fun Product.getPriceInEuros(): Double? {
    val info = getProductInfo()
    
    val price = info?.let{
        info.priceInDollars
    }
   
    return price?.let{
        convertToEuros(price)
    }
}
```

Better solution:

```
fun Product.getPriceInEuros() = getProductInfo()?.priceInDollars?.let { convertToEuros(it) }
```

Exercise 2 - You have an updateEmail() function that updates the email address
of a user. Use the apply scope function to update the email address and then the
also scope function to print a log message: Updating email for user with ID:
${it.id}.

My solution:

```
fun updateEmail(user: User, newEmail: String): User = user.apply {
    email = newEmail 
    }.also { println("Updating email for user with ID: ${it.id}") }
```

Documentation solution:

```
fun updateEmail(user: User, newEmail: String): User = user.apply {
this.email = newEmail
}.also { println("Updating email for user with ID: ${it.id}") }
```