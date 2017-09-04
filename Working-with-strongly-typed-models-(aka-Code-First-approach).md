## Contents

<!-- TOC -->

1. [Strongly-typed models](#strongly-typed-models)
2. [Defining a model](#defining-a-model)
    1. [Typing the properties](#typing-the-properties)
        1. [Typing simple elements](#typing-simple-elements)
        2. [Typing Modular content](#typing-modular-content)
    2. [Naming the properties](#naming-the-properties)
    3. [Examples](#examples)
3. [Retrieving content items](#retrieving-content-items)
    1. [Casting to strong types](#casting-to-strong-types)

<!-- /TOC -->

## Strongly-typed models

Besides the [basic methods](https://github.com/Kentico/delivery-sdk-java#basic-querying) for retrieving content items, the `DeliveryClient` supports fetching of strongly-typed models.

```csharp
// Basic retrieval
new DeliveryClient("975bf280-fd91-488c-994c-2f04416e5ee3")
.getItem("article_about_coffee");

// Strongly-typed model retrieval
new DeliveryClient("975bf280-fd91-488c-994c-2f04416e5ee3")
.getItem("article_about_coffee", Article.class);
```

This approach is beneficial for its:

- type safety during compile-time
- convenience of usage by a developer (`article.getArticleTitle()` vs. `@article.getString("article_title")`)
- support of type-dependent functionalities (such as usages in your chosen view template engine)

## Defining a model

The models are simple [JavaBean POJO](https://en.wikipedia.org/wiki/Plain_old_Java_object#JavaBeans) classes, which means they don't have any attached behavior or dependency on an external framework.  Note, you must ensure that you have a [default no-argument constructor](https://en.wikipedia.org/wiki/Nullary_constructor) as well as [setter methods](http://docs.oracle.com/javaee/6/tutorial/doc/gjbbp.html) that are named to match your properties.

### Typing the properties

#### Typing simple elements

Here are the data types you can use for different content type elements:

- Built-in Java types such as `String`, `ZonedDateTime`, `Double` and their nullable equivalents for simple elements like [Number or Text](https://developer.kenticocloud.com/docs/content-structure).
- `List<com.kenticocloud.delivery.Option>` for Multiple choice elements
- `List<com.kenticocloud.delivery.Asset>` for Assets elements
- `List<com.kenticocloud.delivery.Taxonomy>` for Taxonomy elements

#### Typing Modular content

Mapping to individual items of modular content is supported, see [Naming the properties](#naming-the-properties).

To map to several modular content elements, use either `List<T>` or `Map<String, T>`.

Depending on your scenario, use one of the following as the data type parameter:

- Specific content type model (e.g., `Article`) &ndash; when the element contains content items based on a single content type.
- `ContentItem` &ndash; when the element can contain mixed content types and you don't need type safety.

When mapping to a specific content type model as a list or map, you must use the `ContentItemMapping` annotation on the target class to specify the content type it maps too.

```java
@ContentItemMapping("article")
public class Article {
...
}
```

#### Typing Rich text

For Rich text elements, use `String` to receive HTML code resolved using string-based resolver as outlined in [Rendering modular content items in Rich text](https://github.com/Kentico/delivery-sdk-java/wiki/Rendering-modular-content-items-in-Rich-text).

### Naming the properties

By default, the model properties and content type elements are matched by codenames of the elements. The SDK tries to convert the element codenames to [CamelCase](https://en.wikipedia.org/wiki/Camel_case). For example, a content type element with the codename of `article_title` translates to a property called `articleTitle`.

If you need to change the codename of an element the property is bound to, you can enrich the property with the `ElementMapping` annotation.

```java
@ElementMapping("text_field")
public string articleTitle;
```

Modular content elements are matched in the same manner as content type elements.

If you need to change the codename of a single modular content the property is bound to, you can enrich the property with the `ContentItemMapping` annotation.

```java
@ContentItemMapping("origins_of_arabica_bourbon")
ContentItem arabicaBourbonOrigin;
```

### Examples

You can find a sample model at <https://github.com/Kentico/delivery-sdk-java/blob/master/src/test/java/com/kenticocloud/delivery/ArticleItem.java>

## Retrieving content items

All the `getItem` and `getItems` methods have their corresponding methods where you can pass in a Class that represents the model you want to load. The parameters are the same as for the non-generic variants. The only difference is that you have to specify the class for type parameter `<T>`.

### Casting to strong types

Note that it's possible to cast `ContentItemResponse` and `ContentItemsListingResponse` to strongly-typed equivalents by calling `castTo(Class<T> tClass)`.  Calling this method on `ContentItemsListingResponse` returns `List<T>`.
