Based on a schema, generate a markup view for a specific type of object.

# Steps

1. Provide concept as a schema (https://schema.org).
1. Provide type based on schema (https://schema.org/BlogPosting).
1. Fill JSON with correlated properties of the defined type.
1. Markup related data on your HTML.
1. Link related information with your current target object.

## View of JSON LD
<img width="588" alt="image" src="https://user-images.githubusercontent.com/62952674/224700603-0cb3f17b-2aad-4e4f-9316-861a3f105b74.png">


## HTML
```
<html>
  <head>
    <title>Apple Pie by Grandma</title>
    <script type="application/ld+json">
    {
      "@context": "https://schema.org/",
      "@type": "Recipe",
      "name": "Apple Pie by Grandma",
      "author": "Elaine Smith",
      "image": "https://images.edge-generalmills.com/56459281-6fe6-4d9d-984f-385c9488d824.jpg",
      "description": "A classic apple pie.",
      "aggregateRating": {
        "@type": "AggregateRating",
        "ratingValue": "4.8",
        "reviewCount": "7462",
        "bestRating": "5",
        "worstRating": "1"
      },
      "prepTime": "PT30M",
      "totalTime": "PT1H30M",
      "recipeYield": "8",
      "nutrition": {
        "@type": "NutritionInformation",
        "calories": "512 calories"
      },
      "recipeIngredient": [
        "1 box refrigerated pie crusts, softened as directed on box",
        "6 cups thinly sliced, peeled apples (6 medium)"
      ]
    }
    </script>
  </head>
  <body>
  </body>
</html>
```

