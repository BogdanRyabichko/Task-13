# Практическая работа №13
## Введение в систему виджетов Flutter

**Дисциплина:** Разработка мобильных приложений  
**Тема:** Архитектура трёх деревьев, StatelessWidget, StatefulWidget, жизненный цикл State, BuildContext, Keys, MaterialApp и Scaffold.

> Выполнено по структуре и заданиям преподавателя. Все темы, задания для закрепления и 50 смешанных заданий собраны в одном основном файле.
> Исходное задание: https://github.com/U5er01Task/DMA-2026/blob/main/task_13.md

## Цель работы

Изучить декларативный подход Flutter, устройство Widget Tree, Element Tree и RenderObject Tree, научиться создавать StatelessWidget и StatefulWidget, управлять жизненным циклом состояния, получать данные через BuildContext, применять Keys и проектировать экраны с помощью MaterialApp и Scaffold.

## 1. Философия Flutter: архитектура трёх параллельных деревьев

Во Flutter интерфейс описывается декларативно: разработчик задаёт, каким должен быть интерфейс при текущем состоянии приложения. После изменения состояния Flutter обновляет необходимые части экрана. Общий принцип: UI = f(State).

| Дерево | Назначение | Особенности |
|---|---|---|
| Widget Tree | Описание интерфейса | Содержит конфигурации виджетов; виджеты неизменяемы |
| Element Tree | Управление экземплярами | Связывает виджеты с местом в дереве, хранит State |
| RenderObject Tree | Геометрия и отрисовка | Рассчитывает размеры, координаты, ограничения и отображает элементы |

Widget — описание элемента интерфейса. Element — объект, управляющий положением виджета в дереве. RenderObject отвечает за компоновку и отрисовку.

**Сверка (reconciliation).** При перестроении Flutter сопоставляет новый Widget с существующим Element. Если тип и ключ совпадают, Element обычно обновляет конфигурацию и сохраняет состояние. Если тип или ключ отличаются, соответствующая часть дерева может быть заменена.

**Ответ:** три дерева разделяют описание интерфейса, управление его жизненным циклом и физическую отрисовку. Это позволяет часто создавать новые конфигурации Widget, не пересоздавая каждый раз всё дерево отрисовки.

---

## Тема 1. StatelessWidget: декларативная неизменяемость и декомпозиция

StatelessWidget подходит для интерфейса, который зависит от переданных параметров и контекста, но не хранит собственного изменяемого состояния. Все поля такого виджета объявляются final.

Пример карточки курса:

~~~dart
import 'package:flutter/material.dart';

class CourseCard extends StatelessWidget {
  final String title;
  final String teacher;
  final double oldPrice;
  final double newPrice;

  const CourseCard({
    super.key,
    required this.title,
    required this.teacher,
    required this.oldPrice,
    required this.newPrice,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      child: ListTile(
        title: Text(title),
        subtitle: Text('Преподаватель: ' + teacher),
        trailing: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(oldPrice.toStringAsFixed(0) + ' ₽',
              style: const TextStyle(
                decoration: TextDecoration.lineThrough,
              )),
            Text(newPrice.toStringAsFixed(0) + ' ₽'),
          ],
        ),
      ),
    );
  }
}
~~~

### Задания для закрепления — ответы

1. **Карточка курса со скидкой.** Реализация приведена выше. Данные передаются через final-поля, поэтому карточка не хранит собственного состояния.
2. **Индикатор сетевого статуса.** Принимает bool и выбирает цвет, иконку и подпись:
   ~~~dart
   class NetworkStatus extends StatelessWidget {
     final bool online;
     const NetworkStatus({super.key, required this.online});
     @override
     Widget build(BuildContext context) => Row(children: [
       Icon(Icons.circle, size: 12,
         color: online ? Colors.green : Colors.grey),
       const SizedBox(width: 8),
       Text(online ? 'Онлайн' : 'Офлайн'),
     ]);
   }
   ~~~
3. **Кнопка с иконкой и текстом.** Используются IconData и VoidCallback:
   ~~~dart
   class IconTextButton extends StatelessWidget {
     final IconData icon;
     final String label;
     final VoidCallback onPressed;
     const IconTextButton({super.key, required this.icon,
       required this.label, required this.onPressed});
     @override
     Widget build(BuildContext context) => ElevatedButton.icon(
       onPressed: onPressed, icon: Icon(icon), label: Text(label));
   }
   ~~~
4. **Рефакторинг _buildItem().** Вспомогательную функцию следует вынести в отдельный StatelessWidget с параметрами. Это упрощает повторное использование, тестирование и чтение кода; Flutter может эффективнее обновлять независимые поддеревья.
5. **Тестирование const.** Перед виджетом с неизменными параметрами ставится const. Const-объекты могут повторно использоваться, уменьшая количество лишних объектов. Проверить поведение можно через Flutter Inspector и DevTools. Const — оптимизация, а не абсолютная гарантия того, что build никогда не вызовется.

---

## Тема 2. StatefulWidget и жизненный цикл State

StatefulWidget используется, если интерфейс должен изменяться во время работы. Сам StatefulWidget содержит неизменяемые параметры, а объект State хранит изменяемые данные.

### Основные этапы жизненного цикла

1. createState() — создаёт объект State.
2. initState() — однократная начальная настройка.
3. didChangeDependencies() — вызывается после initState и при изменении зависимостей InheritedWidget.
4. build() — строит интерфейс; может вызываться много раз.
5. didUpdateWidget() — вызывается, когда родитель передал новую конфигурацию того же типа и с тем же ключом.
6. deactivate() — State временно удаляется из дерева.
7. dispose() — окончательная очистка ресурсов.

### Пример счётчика

~~~dart
class Counter extends StatefulWidget {
  final int initialValue;
  const Counter({super.key, this.initialValue = 0});

  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  late int count;

  @override
  void initState() {
    super.initState();
    count = widget.initialValue;
  }

  @override
  void didUpdateWidget(covariant Counter oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.initialValue != widget.initialValue) {
      count = widget.initialValue;
    }
  }

  @override
  Widget build(BuildContext context) => Row(
    mainAxisAlignment: MainAxisAlignment.center,
    children: [
      IconButton(
        onPressed: () => setState(() => count--),
        icon: const Icon(Icons.remove),
      ),
      Text(count.toString()),
      IconButton(
        onPressed: () => setState(() => count++),
        icon: const Icon(Icons.add),
      ),
    ],
  );
}
~~~

**Правило setState:** внутри callback изменяются синхронно только данные состояния. Асинхронную операцию выполняют отдельно, а после её завершения проверяют mounted и вызывают setState.

### Задания для закрепления — ответы

1. **Таймер через Timer.periodic.**
   ~~~dart
   import 'dart:async';
   Timer? timer;
   int seconds = 0;

   void start() {
     timer ??= Timer.periodic(const Duration(seconds: 1), (_) {
       if (mounted) setState(() => seconds++);
     });
   }
   void pause() { timer?.cancel(); timer = null; }
   void reset() { pause(); setState(() => seconds = 0); }

   @override
   void dispose() {
     timer?.cancel();
     super.dispose();
   }
   ~~~
2. **Эксперимент с утечкой памяти.** Если не отменить периодический таймер, он продолжит обращаться к объекту State после закрытия экрана. В корректном варианте таймер отменяется в dispose. Эксперимент можно наблюдать в DevTools; оставлять утечку в готовом приложении нельзя.
3. **Изменение внешнего цвета.** Передать цвет параметром StatefulWidget, в didUpdateWidget сравнить oldWidget.color и widget.color. Для плавного перехода использовать AnimatedContainer(duration: const Duration(milliseconds: 300), color: widget.color).
4. **TextEditingController.**
   ~~~dart
   late final TextEditingController controller;
   @override
   void initState() {
     super.initState();
     controller = TextEditingController();
   }
   @override
   void dispose() {
     controller.dispose();
     super.dispose();
   }
   ~~~
   В build используется TextField(controller: controller).
5. **Безопасный setState после задержки.**
   ~~~dart
   Future<void> loadData() async {
     await Future.delayed(const Duration(seconds: 2));
     if (!mounted) return;
     setState(() { /* обновление локального состояния */ });
   }
   ~~~

---

## Тема 3. BuildContext: навигация по дереву и поиск предков

BuildContext представляет положение виджета в Element Tree. С его помощью можно получить данные от предков: тему, размеры экрана, локализацию, состояние Scaffold и другие зависимости.

Примеры:
- Theme.of(context) — текущая тема.
- MediaQuery.sizeOf(context) — размер области приложения.
- ScaffoldMessenger.of(context) — показ SnackBar.
- Navigator.of(context) — навигация.

Контекст, переданный в build родительского виджета, находится выше Scaffold, который этот build возвращает. Поэтому для поиска Scaffold внутри него используют Builder или отдельный дочерний виджет.

### Задания для закрепления — ответы

1. **Динамический цвет от темы.**
   ~~~dart
   final color = Theme.of(context).colorScheme.primary;
   return Container(color: color, width: 100, height: 100);
   ~~~
2. **Ориентация экрана.**
   ~~~dart
   final orientation = MediaQuery.orientationOf(context);
   return Text(orientation == Orientation.landscape
       ? 'Альбомная' : 'Портретная');
   ~~~
3. **SnackBar со временем нажатия.**
   ~~~dart
   ElevatedButton(
     onPressed: () {
       final time = TimeOfDay.now().format(context);
       ScaffoldMessenger.of(context).showSnackBar(
         SnackBar(content: Text('Нажато: ' + time)),
       );
     },
     child: const Text('Показать время'),
   )
   ~~~
4. **Открытие Drawer через Builder.**
   ~~~dart
   Scaffold(
     drawer: const Drawer(child: Center(child: Text('Меню'))),
     body: Builder(builder: (innerContext) => Center(
       child: ElevatedButton(
         onPressed: () => Scaffold.of(innerContext).openDrawer(),
         child: const Text('Открыть меню'),
       ),
     )),
   )
   ~~~
5. **Поиск состояния Form.**
   ~~~dart
   final form = Form.maybeOf(context);
   final isValid = form?.validate() ?? false;
   ~~~
   Вызов выполняется из дочернего элемента, расположенного внутри Form.

---

## Тема 4. Keys: сохранение состояния в динамических списках

Ключи помогают Flutter правильно сопоставлять элементы при перестановке, удалении и обновлении списков.

| Ключ | Назначение |
|---|---|
| ValueKey(value) | Идентификация по строке, числу или другому значению |
| ObjectKey(object) | Идентификация по объекту |
| UniqueKey() | Новый уникальный ключ при каждом создании |
| GlobalKey<T>() | Доступ к состоянию или контексту из другой части дерева |
| PageStorageKey(value) | Сохранение состояния прокрутки между перестроениями |

Для списка задач обычно используют ValueKey(item.id). Ключи должны быть уникальными среди соседних элементов. GlobalKey применяют только тогда, когда локального ключа недостаточно.

### Задания для закрепления — ответы

1. **Эксперимент без Key.** Создать два Stateful-элемента со случайным цветом в initState и поменять их местами. Без ключей состояние может остаться привязанным к позиции, а не к сущности.
2. **Исправление через ValueKey.**
   ~~~dart
   ...items.map((item) => ColorTile(
     key: ValueKey(item.id), color: item.color))
   ~~~
   Теперь Flutter может сопоставить состояние с конкретным id.
3. **Форма через GlobalKey.**
   ~~~dart
   final formKey = GlobalKey<FormState>();
   // Form(key: formKey, child: ...)
   final valid = formKey.currentState?.validate() ?? false;
   ~~~
4. **Сброс состояния через UniqueKey.**
   ~~~dart
   Key timerKey = UniqueKey();
   // TimerWidget(key: timerKey)
   // Для сброса:
   setState(() => timerKey = UniqueKey());
   ~~~
5. **Получение координат виджета.**
   ~~~dart
   final key = GlobalKey();
   // Передать key нужному виджету. После layout:
   final renderObject = key.currentContext?.findRenderObject();
   if (renderObject is RenderBox) {
     final position = renderObject.localToGlobal(Offset.zero);
     final size = renderObject.size;
   }
   ~~~
   Измерение выполняется после построения и layout, например в post-frame callback.

---

## Тема 5. MaterialApp и Scaffold

MaterialApp — корневой виджет Material-приложения. Он задаёт тему, маршруты, локализацию и общую конфигурацию. Scaffold предоставляет типовую структуру экрана: AppBar, body, drawer, floatingActionButton, bottomNavigationBar и другие области.

Пример каркаса:

~~~dart
MaterialApp(
  theme: ThemeData(colorSchemeSeed: Colors.indigo, useMaterial3: true),
  home: Scaffold(
    appBar: AppBar(title: const Text('Главная')),
    drawer: const Drawer(child: SafeArea(child: Text('Меню'))),
    body: const SafeArea(child: Center(child: Text('Содержимое'))),
    floatingActionButton: FloatingActionButton(
      onPressed: () {},
      child: const Icon(Icons.add),
    ),
  ),
)
~~~

### Задания для закрепления — ответы

1. **Прозрачный AppBar и тёмные значки.**
   ~~~dart
   appBar: AppBar(
     backgroundColor: Colors.transparent,
     elevation: 0,
     foregroundColor: Colors.black,
     systemOverlayStyle: SystemUiOverlayStyle.dark,
   )
   ~~~
   Для SystemUiOverlayStyle добавляется импорт package:flutter/services.dart.
2. **Центрированная FAB.**
   ~~~dart
   floatingActionButtonLocation: FloatingActionButtonLocation.centerDocked,
   ~~~
3. **Drawer с заголовком и тремя пунктами.**
   ~~~dart
   drawer: Drawer(child: ListView(children: const [
     UserAccountsDrawerHeader(
       accountName: Text('Пользователь'),
       accountEmail: Text('user@example.com'),
     ),
     ListTile(leading: Icon(Icons.home), title: Text('Главная')),
     ListTile(leading: Icon(Icons.settings), title: Text('Настройки')),
     ListTile(leading: Icon(Icons.info), title: Text('О приложении')),
   ]))
   ~~~
4. **Модальный BottomSheet.**
   ~~~dart
   onPressed: () => showModalBottomSheet<void>(
     context: context,
     builder: (context) => const SafeArea(
       child: Padding(
         padding: EdgeInsets.all(24),
         child: Text('Дополнительные действия'),
       ),
     ),
   )
   ~~~
5. **SafeArea.** Оборачивает содержимое в безопасные отступы, чтобы оно не попадало под системные панели, вырезы и скругления экрана.

---

# 50 смешанных заданий по системе виджетов

Ниже приведены решения и основные конструкции для всех 50 пунктов преподавателя. Примеры относятся к Flutter/Dart и используют стандартные виджеты Material.

## Блок 1. StatelessWidget, декомпозиция и чистый UI (1–10)

1. **Визитка специалиста.** Отдельный StatelessWidget с CircleAvatar, Text имени, Chip должности и кнопкой связи. Данные (имя, должность, callback) передаются через final-поля.
2. **Плитка характеристик товара.** ListTile(leading: Icon(icon), title: Text(title), trailing: Text(value)); иконка, заголовок и значение являются параметрами виджета.
3. **Рейтинг звёздами.** Для i от 0 до 4: если rating >= i + 1 — Icons.star; если rating > i — Icons.star_half; иначе Icons.star_border. Ограничить rating диапазоном 0…5.
4. **Бейдж статуса заказа.** Создать enum OrderStatus { delivered, pending, cancelled }; через switch сопоставить статусы с зелёным, жёлтым и красным цветом, отобразить в Chip.
5. **Индикатор прогресса.** LinearProgressIndicator(value: progress.clamp(0, 1)) и рядом Text с округлённым значением progress * 100 и знаком процента.
6. **Цитата с линией.** Row с Container шириной 4 и цветной вертикальной линией, а справа Expanded с Text и TextStyle(fontStyle: FontStyle.italic).
7. **Карточка баланса.** Container с BoxDecoration(gradient: LinearGradient(...), borderRadius: ...); номер отображается маской, например •••• •••• •••• 1234. Реальные банковские данные в учебный пример не помещаются.
8. **Настройка с переключателем.** Переиспользуемый ListTile(leading: Icon(icon), title: Text(title), trailing: Switch(value: value, onChanged: onChanged)).
9. **Тег категории.** InkWell или ActionChip с названием и Badge(label: Text(count.toString())).
10. **Пустая выдача.** Column с Icon(Icons.search_off), заголовком «Ничего не найдено», пояснением и OutlinedButton сброса фильтров.

## Блок 2. StatefulWidget и жизненный цикл (11–20)

11. **Кнопка-лайк.** StatefulWidget хранит bool liked; setState переключает значение. AnimatedScale меняет scale, Icon(liked ? Icons.favorite : Icons.favorite_border) — вид и цвет.
12. **Секундомер.** State хранит секунды и Timer?; кнопки вызывают start/pause/reset; Timer.periodic обновляет секунды, dispose обязательно вызывает cancel.
13. **Аккордеон.** bool expanded; setState переключает значение; AnimatedCrossFade или AnimatedSize плавно показывает/скрывает содержимое.
14. **Поле телефона.** TextEditingController создаётся в initState и освобождается в dispose; listener форматирует введённые цифры. Для промышленного ввода лучше использовать TextInputFormatter.
15. **Детектор жизненного цикла приложения.** State добавляет WidgetsBindingObserver через WidgetsBinding.instance.addObserver(this) в initState, обрабатывает didChangeAppLifecycleState, удаляет observer в dispose.
16. **Счётчик символов.** TextEditingController + listener; remaining = 200 - controller.text.length; при изменении вызвать setState; в TextField установить maxLength: 200.
17. **Три собственные вкладки.** int selectedIndex; Row из трёх TextButton/ChoiceChip; при нажатии обновить индекс и показывать соответствующее содержимое.
18. **Ползунок громкости.** double volume; Slider(min: 0, max: 1, value: volume, onChanged: (v) => setState(() => volume = v)); иконка выбирается по порогам 0 и 0.5.
19. **Видимость пароля.** bool obscure; TextField(obscureText: obscure) и suffix IconButton, переключающий obscure.
20. **Четыре поля кода.** Создать четыре TextEditingController и четыре FocusNode; у каждого TextField maxLength: 1, при вводе символа запросить фокус следующего поля. Все контроллеры и узлы освобождать в dispose.

## Блок 3. BuildContext, темы и Inherited-навигация (21–30)

21. **Адаптивный заголовок.** fontSize: MediaQuery.sizeOf(context).width * 0.05; при необходимости ограничить размер через clamp.
22. **Диалог подтверждения.**
   ~~~dart
   Future<bool?> showConfirmDialog(BuildContext context) {
     return showDialog<bool>(
       context: context,
       builder: (context) => AlertDialog(
         title: const Text('Подтверждение'),
         content: const Text('Продолжить действие?'),
         actions: [
           TextButton(onPressed: () => Navigator.pop(context, false),
             child: const Text('Отмена')),
           FilledButton(onPressed: () => Navigator.pop(context, true),
             child: const Text('Да')),
         ],
       ),
     );
   }
   ~~~
23. **SnackBar с Undo.** Показать SnackBar с текстом «Элемент удалён» и SnackBarAction(label: 'Отменить', onPressed: restoreItem). Функция restoreItem возвращает элемент в список.
24. **Определение тёмной темы.** final dark = Theme.of(context).brightness == Brightness.dark; затем вывести условный текст.
25. **Сброс родительской формы.** Вложенная кнопка вызывает Form.maybeOf(context)?.reset(). Она должна находиться внутри Form.
26. **Верхний системный отступ.** final top = MediaQuery.paddingOf(context).top; вывести значение через Text.
27. **Скрытие клавиатуры.** Обернуть область в GestureDetector(behavior: HitTestBehavior.opaque, onTap: () => FocusScope.of(context).unfocus(), child: ...).
28. **Аргументы маршрута.** final args = ModalRoute.of(context)?.settings.arguments; проверить тип перед приведением: if (args is String).
29. **Диалог выбора цвета.** showDialog<Color> с несколькими кнопками; каждая закрывает диалог через Navigator.pop(context, selectedColor). Результат await используется для обновления состояния вызывающего экрана.
30. **Локальная тема карточки.** Theme(data: Theme.of(context).copyWith(colorScheme: Theme.of(context).colorScheme.copyWith(primary: Colors.deepPurple)), child: const Card(...)).

## Блок 4. Keys и динамические структуры (31–40)

31. **Переставляемый To-Do.** ReorderableListView; каждой строке назначить ValueKey(todo.id). В onReorder удалить элемент со старого индекса и вставить в новый с учётом смещения индекса.
32. **Удаление свайпом.** Обернуть строку в Dismissible(key: ValueKey(item.id), onDismissed: (_) => remove(item.id), child: ...). После удаления обновить список.
33. **Сброс пяти полей.** Создать GlobalKey<FormState> и пять TextEditingController; кнопка вызывает formKey.currentState?.reset() и очищает контроллеры через clear.
34. **Сохранение прокрутки.** У списка указать PageStorageKey('catalog-list'); при переключении вкладок сохранять соответствующую область в дереве или использовать PageStorage.
35. **AnimatedSwitcher.** AnimatedSwitcher(duration: const Duration(milliseconds: 300), child: Icon(isOn ? Icons.play_arrow : Icons.pause, key: ValueKey(isOn))).
36. **ObjectKey.** ProductTile(key: ObjectKey(product), product: product); объект должен представлять ту же сущность при перестановке элементов.
37. **Сброс калькулятора.** Передавать калькулятору хранимый ключ; для очистки создать новый UniqueKey() и обновить родителя через setState.
38. **Размер RenderBox.** Присвоить виджету GlobalKey, после кадра получить key.currentContext?.findRenderObject() as RenderBox?; затем прочитать size.height. Делать это после layout.
39. **Дублирование GlobalKey.** Ошибка возникает, если один GlobalKey одновременно назначен двум элементам в одном дереве. Исправление — создать отдельный ключ для каждого независимого элемента или использовать локальные ValueKey.
40. **Перемещение Stateful-виджета.** Для переноса между разными ветвями дерева можно использовать GlobalKey и Stateful-обёртку; при сложной композиции предпочтительнее вынести состояние плеера выше обоих мест отображения и менять только его представление. Это надёжнее, чем использовать GlobalKey без необходимости.

## Блок 5. Scaffold и композиция (41–50)

41. **Профиль с растягивающейся шапкой.** CustomScrollView со SliverAppBar(expandedHeight: 220, pinned: true, flexibleSpace: FlexibleSpaceBar(title: Text('Профиль'))) и SliverList с содержимым.
42. **Постоянная нижняя панель.** Использовать Scaffold(bottomSheet: PlayerControls(), bottomNavigationBar: NavigationBar(...)) либо showBottomSheet с сохранением PersistentBottomSheetController.
43. **Две FAB.** В floatingActionButton поместить Row(mainAxisSize: MainAxisSize.min) с двумя FloatingActionButton и SizedBox между ними.
44. **Настройки с секциями.** ListView из Card/Container с BorderRadius.circular(16); каждый раздел содержит заголовок и несколько SwitchListTile или ListTile.
45. **Волнообразная шапка.** Создать ShapeBorder на основе CustomPainter или использовать ClipPath с CustomClipper<Path> вокруг AppBar. Свойство shape стандартного AppBar само по себе не создаёт произвольную волну.
46. **Зафиксированный подвал заказа.** Scaffold(body: ListView(...), bottomNavigationBar: SafeArea(child: CheckoutSummary(...))); итоговая цена и кнопка находятся вне прокручиваемого списка.
47. **Загрузочный оверлей.** Stack из страницы и условного Positioned.fill с полупрозрачным ColoredBox и Center(child: CircularProgressIndicator()) при loading == true.
48. **Drawer с анимацией профиля.** В Drawer использовать StatefulWidget и AnimatedContainer/AnimatedSize; при выборе подменю менять bool expanded и размеры аватара.
49. **Вложенная навигация.** Для вкладки создать отдельный Navigator с собственным navigatorKey и маршрутами; внешний BottomNavigationBar переключает вкладки, сохраняя состояние их Navigator.
50. **Итоговый экран мобильного банка.** Декомпозировать на BankHomeScreen, GradientHeader, NotificationButton, CardsPager, QuickActions, TransactionList и TransactionTile. Использовать PageView для карт, Row для действий, Dismissible(key: ValueKey(transaction.id)) для операций и Scaffold для каркаса. Каждый компонент отвечает за одну часть интерфейса; данные и callbacks передаются параметрами. В учебном макете использовать вымышленные имена и номера карт.

---

## Итоговый вывод

В ходе практической работы рассмотрены три дерева Flutter и принцип декларативного построения интерфейса. Разобраны различия между StatelessWidget и StatefulWidget, этапы жизненного цикла State, безопасная работа с таймерами и контроллерами, получение данных через BuildContext, назначение ValueKey, ObjectKey, UniqueKey и GlobalKey. Также изучены MaterialApp и основные области Scaffold. Практические задания показывают, как применять эти механизмы при создании интерактивных экранов.

**Примечание о проверке:** это единый учебный файл с решениями и примерами. Для запуска отдельных Dart-фрагментов их нужно поместить в Flutter-проект с импортами и соответствующими моделями данных. Компиляция в данной работе не заявляется как выполненная.
