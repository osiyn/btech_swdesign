# btech_swdesign

### Mодуль «Учет финансов» ТигрБанка

## Проблемы

1. При добавлении поддержки мультивалютных счетов
```Java
// Текущая модель:
private Money balance; // Одна валюта на счет

// Проблема: невозможность хранить USD + EUR в одном счете
```

2. Добавление переводов
```Java
// Текущая структура Operation:
private final UUID bankAccountId; // Только ОДИН счет!

// Проблема: для перевода нужны два счета
```

3. Нужно абстрагировать хранилища в репозиториях
```Java
// В репозиториях:
private final Map<UUID, T> storage = new HashMap<>();
```

## Введение абстракций

1. Интерфейсы репозиториев: подготовка к переходу в БД

```Java
// С абстракцией:
public class OperationService {
    private final IOperationRepository repo; // ЗАВИСИМОСТЬ ОТ АБСТРАКЦИИ
    public OperationService(IOperationRepository repo) { this.repo = repo; }
}
```

2. Интерфейсы сервисов: расширения для бизнес-логики

3. Фабрика зависимостей - реализация DI container с последующим переходом к реализации из Spring Boot

## Build

```bash
$ mvn clean package
$ java -jar ./target/tigerbank-1.0.0.jar
```