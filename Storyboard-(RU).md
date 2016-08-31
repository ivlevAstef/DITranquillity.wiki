# Storyboard

## Объявление зависимостей для ViewController
Для объявления viewController в который будут внедрятся зависимости, регистрируем тип с временем жизни `instancePerRequest()`. Выглядит это так:

```Swift
builder.register(YourViewController)
  .instancePerRequest()
  .dependency { scope, viewController in viewController.dependency = *!scope }
```

## Создание Storyboard
Чтобы storyboard 