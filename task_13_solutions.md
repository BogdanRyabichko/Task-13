# Практическая работа №13 — Введение в систему виджетов Flutter

**Выполнил:** Bogdan Ryabichko  
**Репозиторий:** Task-13  
**Формат:** единый документ. После каждого задания преподавателя сразу приведено решение.

---

## Цель и основные понятия

Во Flutter интерфейс описывается декларативно: UI является функцией текущего состояния приложения (`UI = f(State)`). Приложение строится из виджетов, а фреймворк поддерживает три связанных дерева:

- **Widget Tree** — неизменяемые конфигурации интерфейса. Создаются часто и сами по себе не хранят изменяемое состояние.
- **Element Tree** — связывает виджеты с их местом в дереве, управляет жизненным циклом и хранит объекты `State`.
- **RenderObject Tree** — отвечает за измерение размеров, расположение, отрисовку и обработку hit-test.

При обновлении Flutter сопоставляет тип и ключ нового виджета с существующим элементом. Если тип и ключ совпадают, элемент обычно переиспользуется; если нет — соответствующая часть дерева заменяется.

**StatelessWidget** подходит для интерфейса, который зависит от входных параметров и контекста. Его поля объявляются `final`. **StatefulWidget** нужен, когда UI меняется со временем: конфигурация находится в виджете, изменяемые данные — в объекте `State`.

Жизненный цикл State: `createState → initState → didChangeDependencies → build`; при изменении параметров родителя вызывается `didUpdateWidget`; при временном удалении — `deactivate`; при окончательном удалении — `dispose`. В `dispose` освобождают таймеры, контроллеры и подписки. Внутри `setState` меняют только синхронные локальные данные, а асинхронную работу выполняют до вызова `setState`.

**BuildContext** представляет положение элемента в дереве. Через него получают тему, размеры экрана, навигацию и ближайшие зависимости. Контекст должен находиться ниже нужного предка; если это не так, используют `Builder` или отдельный дочерний виджет.

**Keys** помогают Flutter правильно сопоставлять элементы: `ValueKey` — по значению, `ObjectKey` — по объекту, `UniqueKey` — всегда уникальный ключ, `PageStorageKey` — сохранение состояния прокрутки, `GlobalKey` — доступ к состоянию/контексту и перемещение элемента между ветвями. Ключи в одном списке должны быть уникальными.

**MaterialApp** задаёт тему, маршруты и локализацию. **Scaffold** формирует каркас Material-экрана: AppBar, body, Drawer, FAB, нижние панели и другие области.

> Примечание: кодовые фрагменты ниже предназначены для размещения в проекте Flutter с импортом `package:flutter/material.dart`. Для примеров с таймером также нужен `dart:async`. Некоторые ответы показывают ключевую реализацию, которую можно встроить в отдельный экран или класс.

---

# Тема 1. StatelessWidget: декларативная неизменяемость и декомпозиция

### Задание 1. Карточка курса со скидкой
**Решение:**
```dart
class CourseCard extends StatelessWidget {
  final String title, teacher;
  final double oldPrice, price;
  const CourseCard({super.key, required this.title, required this.teacher,
    required this.oldPrice, required this.price});
  @override
  Widget build(BuildContext context) => Card(child: ListTile(
    title: Text(title), subtitle: Text('Преподаватель: $teacher'),
    trailing: Column(mainAxisAlignment: MainAxisAlignment.center,
      children: [Text('${oldPrice.toStringAsFixed(0)} ₽',
        style: const TextStyle(decoration: TextDecoration.lineThrough)),
        Text('${price.toStringAsFixed(0)} ₽',
          style: const TextStyle(color: Colors.green))])));
}
```

### Задание 2. Индикатор сетевого статуса
**Решение:**
```dart
class NetworkStatus extends StatelessWidget {
  final bool online;
  const NetworkStatus({super.key, required this.online});
  @override
  Widget build(BuildContext context) => Row(mainAxisSize: MainAxisSize.min,
    children: [Icon(Icons.circle, size: 12,
      color: online ? Colors.green : Colors.grey),
      const SizedBox(width: 8), Text(online ? 'Онлайн' : 'Офлайн')]);
}
```

### Задание 3. Кнопка с иконкой и текстом
**Решение:**
```dart
class IconTextButton extends StatelessWidget {
  final IconData icon; final String text; final VoidCallback onPressed;
  const IconTextButton({super.key, required this.icon,
    required this.text, required this.onPressed});
  @override
  Widget build(BuildContext context) => ElevatedButton.icon(
    onPressed: onPressed, icon: Icon(icon), label: Text(text));
}
```

### Задание 4. Рефакторинг вспомогательного метода в отдельный виджет
**Решение:** вместо метода `_buildItem()` создаю отдельный компонент. Он получает данные через параметры, имеет собственный `build` и может быть переиспользован независимо.
```dart
class ItemTile extends StatelessWidget {
  final String title; final IconData icon;
  const ItemTile({super.key, required this.title, required this.icon});
  @override
  Widget build(BuildContext context) =>
    ListTile(leading: Icon(icon), title: Text(title));
}
// Использование: const ItemTile(title: 'Профиль', icon: Icons.person)
```
Декомпозиция упрощает поддержку и тестирование. `const`-экземпляры позволяют Flutter повторно использовать неизменяемые конфигурации, но не гарантируют, что родительский `build` никогда не будет вызван.

### Задание 5. Тестирование константности
**Решение:** в родительском виджете создаю `const Text('Пример')` или другой виджет с константным конструктором. Запускаю приложение и открываю Flutter Inspector; сравниваю поведение при изменении родителя. `const` позволяет повторно использовать один объект конфигурации, но сам по себе не блокирует все вызовы `build()`.

---

# Тема 2. StatefulWidget и жизненный цикл State

### Задание 1. Таймер на базе StatefulWidget
**Решение:**
```dart
import 'dart:async';
class StopwatchView extends StatefulWidget {
  const StopwatchView({super.key});
  @override State<StopwatchView> createState() => _StopwatchViewState();
}
class _StopwatchViewState extends State<StopwatchView> {
  Timer? timer; int seconds = 0;
  @override void initState() {
    super.initState();
    timer = Timer.periodic(const Duration(seconds: 1), (_) {
      if (mounted) setState(() => seconds++);
    });
  }
  @override void dispose() { timer?.cancel(); super.dispose(); }
  @override Widget build(BuildContext context) =>
    Text('Прошло: $seconds сек.');
}
```

### Задание 2. Эксперимент с утечкой памяти
**Решение:** для безопасного варианта таймер обязательно отменяется в `dispose`. Чтобы изучить ошибку, сравниваю число активных таймеров и сообщения DevTools при многократном открытии/закрытии экрана; намеренно оставлять утечку в итоговом приложении нельзя.
```dart
@override
void dispose() {
  timer?.cancel(); // предотвращает повторные вызовы после удаления экрана
  super.dispose();
}
```

### Задание 3. Отслеживание изменений в didUpdateWidget
**Решение:**
```dart
class ColorButton extends StatefulWidget {
  final Color color;
  const ColorButton({super.key, required this.color});
  @override State<ColorButton> createState() => _ColorButtonState();
}
class _ColorButtonState extends State<ColorButton> {
  late Color current;
  @override void initState() { super.initState(); current = widget.color; }
  @override void didUpdateWidget(covariant ColorButton oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.color != widget.color) current = widget.color;
  }
  @override Widget build(BuildContext context) =>
    AnimatedContainer(duration: const Duration(milliseconds: 300),
      color: current, padding: const EdgeInsets.all(16),
      child: const Text('Цвет обновляется'));
}
```

### Задание 4. Поле ввода с TextEditingController
**Решение:**
```dart
class NameField extends StatefulWidget {
  const NameField({super.key});
  @override State<NameField> createState() => _NameFieldState();
}
class _NameFieldState extends State<NameField> {
  late final TextEditingController controller;
  @override void initState() {
    super.initState(); controller = TextEditingController();
  }
  @override void dispose() { controller.dispose(); super.dispose(); }
  @override Widget build(BuildContext context) =>
    TextField(controller: controller, decoration:
      const InputDecoration(labelText: 'Введите имя'));
}
```

### Задание 5. Безопасный вызов setState после задержки
**Решение:**
```dart
Future<void> loadLater() async {
  await Future.delayed(const Duration(seconds: 2));
  if (!mounted) return;
  setState(() { /* обновление локального состояния */ });
}
```
Проверка `mounted` не позволяет обращаться к уже удалённому State.

---

# Тема 3. BuildContext: навигация по дереву и поиск предков

### Задание 1. Динамический цвет от темы
**Решение:**
```dart
@override
Widget build(BuildContext context) => Container(
  color: Theme.of(context).colorScheme.primary,
  padding: const EdgeInsets.all(20),
  child: const Text('Цвет из текущей темы'));
```

### Задание 2. Определение ориентации через MediaQuery
**Решение:**
```dart
final orientation = MediaQuery.orientationOf(context);
final label = orientation == Orientation.landscape
    ? 'Альбомная' : 'Портретная';
return Text(label);
```

### Задание 3. Показ SnackBar через ScaffoldMessenger
**Решение:**
```dart
ElevatedButton(onPressed: () {
  final time = TimeOfDay.now().format(context);
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Нажато в $time')));
}, child: const Text('Показать сообщение'))
```

### Задание 4. Использование Builder для открытия Drawer
**Решение:**
```dart
Scaffold(
  drawer: const Drawer(child: Center(child: Text('Меню'))),
  body: Builder(builder: (innerContext) => Center(
    child: ElevatedButton(
      onPressed: () => Scaffold.of(innerContext).openDrawer(),
      child: const Text('Открыть меню')))));
```
Внутренний контекст создан ниже Scaffold и поэтому может найти его.

### Задание 5. Поиск ближайшего родительского FormState
**Решение:**
```dart
final form = Form.maybeOf(context);
final valid = form?.validate() ?? false;
if (valid) debugPrint('Форма заполнена верно');
```
`maybeOf` возвращает null, если родительской формы нет, поэтому результат проверяется.

---

# Тема 4. Ключи (Keys): сохранение состояния в динамических структурах

### Задание 1. Эксперимент со сдвигом состояния
**Решение:** создаю два Stateful-элемента со случайным цветом в `initState`, затем меняю порядок элементов. Без ключей Flutter может сопоставить элементы по позиции, из-за чего состояние останется на прежнем месте.
```dart
class ColorBox extends StatefulWidget {
  final String name;
  const ColorBox({super.key, required this.name});
  @override State<ColorBox> createState() => _ColorBoxState();
}
class _ColorBoxState extends State<ColorBox> {
  late final Color color = Colors.primaries[
    DateTime.now().microsecond % Colors.primaries.length];
  @override Widget build(BuildContext context) =>
    Container(color: color, padding: const EdgeInsets.all(20),
      child: Text(widget.name));
}
```

### Задание 2. Исправление бага через ValueKey
**Решение:**
```dart
...items.map((item) => ColorBox(
  key: ValueKey(item.id), name: item.name))
```
У каждого элемента должен быть постоянный уникальный идентификатор. Тогда состояние сопоставляется с данными, а не только с позицией.

### Задание 3. Управление формой через GlobalKey
**Решение:**
```dart
final formKey = GlobalKey<FormState>();
Form(key: formKey, child: Column(children: [
  TextFormField(validator: (v) =>
    v != null && v.contains('@') ? null : 'Введите email'),
  ElevatedButton(onPressed: () {
    final valid = formKey.currentState!.validate();
    if (valid) debugPrint('Email принят');
  }, child: const Text('Проверить')),
]))
```

### Задание 4. Сброс состояния через UniqueKey
**Решение:**
```dart
UniqueKey timerKey = UniqueKey();
// При нажатии:
setState(() => timerKey = UniqueKey());
// В дереве:
TimerWidget(key: timerKey)
```
Новый ключ заставляет Flutter создать новый элемент и новое состояние дочернего виджета.

### Задание 5. Вычисление абсолютных координат
**Решение:**
```dart
final key = GlobalKey();
ElevatedButton(key: key, onPressed: () {
  final render = key.currentContext?.findRenderObject()
      as RenderBox?;
  if (render != null) {
    final position = render.localToGlobal(Offset.zero);
    debugPrint('x=${position.dx}, y=${position.dy}');
  }
}, child: const Text('Измерить'))
```
Координаты вычисляются после размещения виджета в дереве.

---

# Тема 5. MaterialApp и Scaffold

### Задание 1. Смена цвета статус-бара
**Решение:**
```dart
AppBar(
  backgroundColor: Colors.transparent,
  elevation: 0,
  foregroundColor: Colors.black,
  systemOverlayStyle: SystemUiOverlayStyle.dark,
)
```
Для `SystemUiOverlayStyle` добавляю импорт `package:flutter/services.dart`.

### Задание 2. Центрированная плавающая кнопка
**Решение:**
```dart
Scaffold(
  floatingActionButtonLocation: FloatingActionButtonLocation.centerDocked,
  floatingActionButton: FloatingActionButton(
    onPressed: () {}, child: const Icon(Icons.add)))
```

### Задание 3. Drawer с заголовком и тремя пунктами
**Решение:**
```dart
Drawer(child: ListView(children: [
  const UserAccountsDrawerHeader(
    accountName: Text('Пользователь'),
    accountEmail: Text('user@example.com')),
  ListTile(leading: const Icon(Icons.home), title: const Text('Главная'),
    onTap: () {}),
  ListTile(leading: const Icon(Icons.settings), title: const Text('Настройки'),
    onTap: () {}),
  ListTile(leading: const Icon(Icons.info), title: const Text('О приложении'),
    onTap: () {}),
]))
```

### Задание 4. Открытие модального BottomSheet
**Решение:**
```dart
ElevatedButton(onPressed: () {
  showModalBottomSheet<void>(context: context,
    builder: (context) => const SafeArea(
      child: Padding(padding: EdgeInsets.all(24),
        child: Text('Панель действий'))));
}, child: const Text('Открыть панель'))
```

### Задание 5. Безопасная зона SafeArea
**Решение:**
```dart
Scaffold(body: SafeArea(
  child: ListView(children: const [Text('Содержимое экрана')])) )
```
SafeArea добавляет отступы, чтобы контент не попадал под системные области: вырез камеры, статус-бар и нижнюю системную панель.

---

# 50 смешанных заданий по системе виджетов (Widget Mastery)

## Блок 1. StatelessWidget, декомпозиция и чистый UI

### Задание 1. Визитка специалиста
**Решение:**
```dart
class SpecialistCard extends StatelessWidget {
  final String name, role; final VoidCallback onContact;
  const SpecialistCard({super.key, required this.name, required this.role,
    required this.onContact});
  @override Widget build(BuildContext context) => Card(child: ListTile(
    leading: const CircleAvatar(child: Icon(Icons.person)),
    title: Text(name), subtitle: Text(role),
    trailing: IconButton(icon: const Icon(Icons.message),
      onPressed: onContact)));
}
```

### Задание 2. Плитка характеристик товара
**Решение:**
```dart
class PropertyTile extends StatelessWidget {
  final IconData icon; final String title, value;
  const PropertyTile({super.key, required this.icon,
    required this.title, required this.value});
  @override Widget build(BuildContext context) => ListTile(
    leading: Icon(icon), title: Text(title), trailing: Text(value));
}
```

### Задание 3. Рейтинг звёздами
**Решение:**
```dart
class RatingStars extends StatelessWidget {
  final double rating;
  const RatingStars({super.key, required this.rating});
  @override Widget build(BuildContext context) => Row(
    mainAxisSize: MainAxisSize.min,
    children: List.generate(5, (i) {
      final value = rating - i;
      return Icon(value >= 1 ? Icons.star :
        value >= .5 ? Icons.star_half : Icons.star_border,
        color: Colors.amber);
    }));
}
```

### Задание 4. Бейдж статуса заказа
**Решение:**
```dart
enum OrderStatus { done, waiting, canceled }
class StatusBadge extends StatelessWidget {
  final OrderStatus status;
  const StatusBadge({super.key, required this.status});
  @override Widget build(BuildContext context) {
    final color = switch (status) {
      OrderStatus.done => Colors.green,
      OrderStatus.waiting => Colors.orange,
      OrderStatus.canceled => Colors.red,
    };
    return Chip(label: Text(status.name), backgroundColor: color.withValues(alpha: .12));
  }
}
```
Для старой версии Dart вместо switch-expression используется обычный `switch`.

### Задание 5. Индикатор прогресса с процентами
**Решение:**
```dart
class ProgressLabel extends StatelessWidget {
  final double value;
  const ProgressLabel({super.key, required this.value});
  @override Widget build(BuildContext context) => Stack(
    alignment: Alignment.center, children: [
      LinearProgressIndicator(value: value.clamp(0, 1).toDouble(),
        minHeight: 22),
      Text('${(value.clamp(0, 1) * 100).round()}%'),
    ]);
}
```

### Задание 6. Цитата с декоративной линией
**Решение:**
```dart
class QuoteBox extends StatelessWidget {
  final String quote;
  const QuoteBox({super.key, required this.quote});
  @override Widget build(BuildContext context) => Row(children: [
    Container(width: 4, height: 55, color: Colors.indigo),
    const SizedBox(width: 12),
    Expanded(child: Text(quote,
      style: const TextStyle(fontStyle: FontStyle.italic))),
  ]);
}
```

### Задание 7. Карточка баланса карты
**Решение:**
```dart
class BankCard extends StatelessWidget {
  final String balance, lastFour;
  const BankCard({super.key, required this.balance, required this.lastFour});
  @override Widget build(BuildContext context) => Container(
    padding: const EdgeInsets.all(20),
    decoration: BoxDecoration(
      gradient: const LinearGradient(colors: [Colors.indigo, Colors.blue]),
      borderRadius: BorderRadius.circular(18)),
    child: Column(crossAxisAlignment: CrossAxisAlignment.start,
      children: [Text(balance, style: const TextStyle(
        color: Colors.white, fontSize: 24)),
        Text('•••• •••• •••• $lastFour',
          style: const TextStyle(color: Colors.white))]));
}
```

### Задание 8. Элемент настроек с переключателем
**Решение:**
```dart
class SettingSwitch extends StatelessWidget {
  final String title; final IconData icon;
  final bool value; final ValueChanged<bool> onChanged;
  const SettingSwitch({super.key, required this.title, required this.icon,
    required this.value, required this.onChanged});
  @override Widget build(BuildContext context) => SwitchListTile(
    secondary: Icon(icon), title: Text(title),
    value: value, onChanged: onChanged);
}
```

### Задание 9. Тег категории со счётчиком
**Решение:**
```dart
class CategoryTag extends StatelessWidget {
  final String title; final int count; final VoidCallback onTap;
  const CategoryTag({super.key, required this.title,
    required this.count, required this.onTap});
  @override Widget build(BuildContext context) => ActionChip(
    label: Text('$title  $count'), onPressed: onTap);
}
```

### Задание 10. Экран пустой выдачи
**Решение:**
```dart
class EmptyState extends StatelessWidget {
  final VoidCallback onReset;
  const EmptyState({super.key, required this.onReset});
  @override Widget build(BuildContext context) => Center(child: Column(
    mainAxisSize: MainAxisSize.min, children: [
      const Icon(Icons.search_off, size: 64),
      const Text('Ничего не найдено'),
      ElevatedButton(onPressed: onReset,
        child: const Text('Сбросить фильтр')),
    ]));
}
```

## Блок 2. StatefulWidget и жизненный цикл

### Задание 11. Интерактивная кнопка-лайк
**Решение:**
```dart
class LikeButton extends StatefulWidget {
  const LikeButton({super.key});
  @override State<LikeButton> createState() => _LikeButtonState();
}
class _LikeButtonState extends State<LikeButton> {
  bool liked = false;
  @override Widget build(BuildContext context) => AnimatedScale(
    scale: liked ? 1.2 : 1, duration: const Duration(milliseconds: 180),
    child: IconButton(icon: Icon(Icons.favorite,
      color: liked ? Colors.red : Colors.grey),
      onPressed: () => setState(() => liked = !liked)));
}
```

### Задание 12. Секундомер тренировки
**Решение:**
```dart
class WorkoutTimer extends StatefulWidget {
  const WorkoutTimer({super.key});
  @override State<WorkoutTimer> createState() => _WorkoutTimerState();
}
class _WorkoutTimerState extends State<WorkoutTimer> {
  Timer? timer; int seconds = 0;
  void start() { timer ??= Timer.periodic(const Duration(seconds: 1),
    (_) { if (mounted) setState(() => seconds++); }); }
  void pause() { timer?.cancel(); timer = null; }
  void reset() { pause(); setState(() => seconds = 0); }
  @override void dispose() { timer?.cancel(); super.dispose(); }
  @override Widget build(BuildContext context) => Column(children: [
    Text('$seconds сек.'), Wrap(children: [
      ElevatedButton(onPressed: start, child: const Text('Старт')),
      ElevatedButton(onPressed: pause, child: const Text('Пауза')),
      ElevatedButton(onPressed: reset, child: const Text('Сброс'))])]);
}
```

### Задание 13. Аккордеон
**Решение:**
```dart
class Accordion extends StatefulWidget {
  const Accordion({super.key});
  @override State<Accordion> createState() => _AccordionState();
}
class _AccordionState extends State<Accordion> {
  bool expanded = false;
  @override Widget build(BuildContext context) => Column(children: [
    ListTile(title: const Text('Подробнее'),
      trailing: Icon(expanded ? Icons.expand_less : Icons.expand_more),
      onTap: () => setState(() => expanded = !expanded)),
    AnimatedCrossFade(firstChild: const SizedBox(),
      secondChild: const Text('Дополнительная информация'),
      crossFadeState: expanded ? CrossFadeState.showSecond :
        CrossFadeState.showFirst,
      duration: const Duration(milliseconds: 250))]);
}
```

### Задание 14. Поле ввода с маской телефона
**Решение:**
```dart
class PhoneField extends StatefulWidget {
  const PhoneField({super.key});
  @override State<PhoneField> createState() => _PhoneFieldState();
}
class _PhoneFieldState extends State<PhoneField> {
  final controller = TextEditingController();
  @override void dispose() { controller.dispose(); super.dispose(); }
  void format(String value) {
    final digits = value.replaceAll(RegExp(r'\D'), '');
    final text = digits.isEmpty ? '' : '+7 $digits';
    controller.value = TextEditingValue(text: text,
      selection: TextSelection.collapsed(offset: text.length));
  }
  @override Widget build(BuildContext context) => TextField(
    controller: controller, keyboardType: TextInputType.phone,
    onChanged: format, decoration: const InputDecoration(labelText: 'Телефон'));
}
```
Для полноценного промышленного форматирования применяют специализированный input formatter; этот пример показывает базовую обработку цифр.

### Задание 15. Детектор сворачивания приложения
**Решение:**
```dart
class LifecycleView extends StatefulWidget {
  const LifecycleView({super.key});
  @override State<LifecycleView> createState() => _LifecycleViewState();
}
class _LifecycleViewState extends State<LifecycleView>
    with WidgetsBindingObserver {
  String status = 'Активно';
  @override void initState() {
    super.initState(); WidgetsBinding.instance.addObserver(this);
  }
  @override void didChangeAppLifecycleState(AppLifecycleState state) {
    setState(() => status = state.name);
  }
  @override void dispose() {
    WidgetsBinding.instance.removeObserver(this); super.dispose();
  }
  @override Widget build(BuildContext context) => Text(status);
}
```

### Задание 16. Счётчик символов
**Решение:**
```dart
class ReviewField extends StatefulWidget {
  const ReviewField({super.key});
  @override State<ReviewField> createState() => _ReviewFieldState();
}
class _ReviewFieldState extends State<ReviewField> {
  String text = '';
  @override Widget build(BuildContext context) => Column(children: [
    TextField(maxLength: 200, onChanged: (v) => setState(() => text = v)),
    Text('Осталось ${200 - text.length} из 200')]);
}
```

### Задание 17. Переключатель трёх вкладок без TabBar
**Решение:**
```dart
class CustomTabs extends StatefulWidget {
  const CustomTabs({super.key});
  @override State<CustomTabs> createState() => _CustomTabsState();
}
class _CustomTabsState extends State<CustomTabs> {
  int index = 0;
  @override Widget build(BuildContext context) => Column(children: [
    Row(children: List.generate(3, (i) => Expanded(child: TextButton(
      onPressed: () => setState(() => index = i),
      child: Text('Вкладка ${i + 1}',
        style: TextStyle(fontWeight: index == i
          ? FontWeight.bold : FontWeight.normal)))))),
    Text(['Главная', 'Каталог', 'Профиль'][index])]);
}
```

### Задание 18. Ползунок громкости
**Решение:**
```dart
class VolumeControl extends StatefulWidget {
  const VolumeControl({super.key});
  @override State<VolumeControl> createState() => _VolumeControlState();
}
class _VolumeControlState extends State<VolumeControl> {
  double volume = .5;
  @override Widget build(BuildContext context) {
    final icon = volume == 0 ? Icons.volume_off :
      volume < .5 ? Icons.volume_down : Icons.volume_up;
    return Row(children: [Icon(icon), Expanded(child: Slider(
      value: volume, onChanged: (v) => setState(() => volume = v)))]);
  }
}
```

### Задание 19. Переключатель видимости пароля
**Решение:**
```dart
class PasswordField extends StatefulWidget {
  const PasswordField({super.key});
  @override State<PasswordField> createState() => _PasswordFieldState();
}
class _PasswordFieldState extends State<PasswordField> {
  bool hidden = true;
  @override Widget build(BuildContext context) => TextField(
    obscureText: hidden, decoration: InputDecoration(labelText: 'Пароль',
      suffixIcon: IconButton(icon: Icon(hidden ? Icons.visibility :
        Icons.visibility_off), onPressed: () =>
          setState(() => hidden = !hidden))));
}
```

### Задание 20. Автоматический переход фокуса между четырьмя полями
**Решение:**
```dart
class SmsCodeFields extends StatefulWidget {
  const SmsCodeFields({super.key});
  @override State<SmsCodeFields> createState() => _SmsCodeFieldsState();
}
class _SmsCodeFieldsState extends State<SmsCodeFields> {
  final nodes = List.generate(4, (_) => FocusNode());
  @override void dispose() {
    for (final node in nodes) { node.dispose(); } super.dispose();
  }
  @override Widget build(BuildContext context) => Row(
    children: List.generate(4, (i) => SizedBox(width: 48, child: TextField(
      focusNode: nodes[i], maxLength: 1, keyboardType: TextInputType.number,
      decoration: const InputDecoration(counterText: ''),
      onChanged: (v) { if (v.isNotEmpty && i < 3) {
        nodes[i + 1].requestFocus();
      } }))));
}
```

## Блок 3. BuildContext, темы и Inherited-навигация

### Задание 21. Адаптивный размер шрифта
**Решение:**
```dart
final width = MediaQuery.sizeOf(context).width;
return Text('Заголовок', style: TextStyle(fontSize: width * .05));
```

### Задание 22. Диалог подтверждения с результатом bool
**Решение:**
```dart
Future<bool?> showConfirmDialog(BuildContext context) =>
  showDialog<bool>(context: context, builder: (context) =>
    AlertDialog(title: const Text('Подтверждение'),
      content: const Text('Продолжить действие?'),
      actions: [
        TextButton(onPressed: () => Navigator.pop(context, false),
          child: const Text('Нет')),
        TextButton(onPressed: () => Navigator.pop(context, true),
          child: const Text('Да')),
      ]));
```

### Задание 23. SnackBar с Undo
**Решение:**
```dart
ScaffoldMessenger.of(context).showSnackBar(SnackBar(
  content: const Text('Элемент удалён'),
  action: SnackBarAction(label: 'Отменить', onPressed: undoDelete)));
```

### Задание 24. Проверка тёмной темы
**Решение:**
```dart
final dark = Theme.of(context).brightness == Brightness.dark;
return Text(dark ? 'Активна темная тема' : 'Активна светлая тема');
```

### Задание 25. Поиск родительской формы и reset
**Решение:**
```dart
class ResetFormButton extends StatelessWidget {
  const ResetFormButton({super.key});
  @override Widget build(BuildContext context) => ElevatedButton(
    onPressed: () => Form.maybeOf(context)?.reset(),
    child: const Text('Очистить форму'));
}
```
Кнопка должна быть потомком соответствующего `Form`.

### Задание 26. Высота верхнего системного отступа
**Решение:**
```dart
return Text('Верхний отступ: ${MediaQuery.paddingOf(context).top} px');
```

### Задание 27. Закрытие клавиатуры по нажатию на свободное место
**Решение:**
```dart
GestureDetector(
  behavior: HitTestBehavior.translucent,
  onTap: () => FocusScope.of(context).unfocus(),
  child: const SizedBox.expand())
```
В реальном экране этот GestureDetector оборачивает основное содержимое.

### Задание 28. Чтение аргументов маршрута
**Решение:**
```dart
final args = ModalRoute.of(context)?.settings.arguments;
final userId = args is String ? args : 'не указан';
return Text('Пользователь: $userId');
```
Передача: `Navigator.pushNamed(context, '/profile', arguments: '42')`.

### Задание 29. Диалог выбора цвета с возвратом результата
**Решение:**
```dart
Future<Color?> chooseColor(BuildContext context) =>
  showDialog<Color>(context: context, builder: (context) =>
    AlertDialog(title: const Text('Выберите цвет'),
      content: Wrap(children: [Colors.red, Colors.green, Colors.blue]
        .map((c) => IconButton(icon: Icon(Icons.circle, color: c),
          onPressed: () => Navigator.pop(context, c))).toList())));
```
Вызывающий экран получает `final color = await chooseColor(context)` и обновляет состояние, если цвет не null.

### Задание 30. Локальная тема для одной карточки
**Решение:**
```dart
Theme(data: Theme.of(context).copyWith(
  colorScheme: Theme.of(context).colorScheme.copyWith(
    primary: Colors.deepPurple)),
  child: Card(child: Builder(builder: (ctx) =>
    ElevatedButton(onPressed: () {},
      child: const Text('Только локальная тема')))))
```

## Блок 4. Управление состоянием и Keys

### Задание 31. To-Do со сменой порядка и ValueKey
**Решение:**
```dart
class TodoList extends StatefulWidget {
  const TodoList({super.key});
  @override State<TodoList> createState() => _TodoListState();
}
class _TodoListState extends State<TodoList> {
  final items = ['Купить продукты', 'Сделать задание', 'Прочитать тему'];
  @override Widget build(BuildContext context) => ReorderableListView(
    onReorder: (oldIndex, newIndex) => setState(() {
      if (newIndex > oldIndex) newIndex--;
      final item = items.removeAt(oldIndex);
      items.insert(newIndex, item);
    }),
    children: [for (final item in items)
      ListTile(key: ValueKey(item), title: Text(item))]);
}
```

### Задание 32. Удаление свайпом через Dismissible
**Решение:**
```dart
Dismissible(key: ValueKey(item.id),
  onDismissed: (_) => setState(() => items.remove(item)),
  background: Container(color: Colors.red),
  child: ListTile(title: Text(item.title)))
```
У каждого элемента должен быть уникальный стабильный `id`.

### Задание 33. Сброс пяти полей формы через GlobalKey
**Решение:**
```dart
final formKey = GlobalKey<FormState>();
final controllers = List.generate(5, (_) => TextEditingController());
// В build:
Form(key: formKey, child: Column(children:
  controllers.map((c) => TextFormField(controller: c)).toList())),
TextButton(onPressed: () {
  for (final c in controllers) { c.clear(); }
  formKey.currentState?.reset();
}, child: const Text('Сбросить'))
// Контроллеры также нужно dispose() в State.
```

### Задание 34. Сохранение позиции прокрутки через PageStorageKey
**Решение:**
```dart
ListView.builder(
  key: const PageStorageKey('catalog-scroll'),
  itemCount: 100,
  itemBuilder: (context, i) => ListTile(title: Text('Элемент $i')))
```
При сохранении вкладок в дереве PageStorage восстанавливает позицию по ключу.

### Задание 35. AnimatedSwitcher с разными ключами
**Решение:**
```dart
AnimatedSwitcher(duration: const Duration(milliseconds: 300),
  child: Icon(isPlaying ? Icons.pause : Icons.play_arrow,
    key: ValueKey(isPlaying)))
```
Изменение ключа сообщает Flutter, что это новый дочерний виджет, и запускает переход.

### Задание 36. ObjectKey для объекта каталога
**Решение:**
```dart
class Product {
  final String id, title;
  Product(this.id, this.title);
}
...products.map((p) => ProductTile(
  key: ObjectKey(p), product: p))
```
`ObjectKey` сравнивает идентичность объекта; если объект каждый раз создаётся заново, надёжнее использовать `ValueKey(p.id)`.

### Задание 37. Сброс состояния калькулятора через UniqueKey
**Решение:**
```dart
Key calculatorKey = UniqueKey();
// При сбросе:
setState(() => calculatorKey = UniqueKey());
// В модальном окне:
Calculator(key: calculatorKey)
```

### Задание 38. Получение высоты отрендеренной карточки
**Решение:**
```dart
final cardKey = GlobalKey();
// Карточка: Card(key: cardKey, child: ...)
WidgetsBinding.instance.addPostFrameCallback((_) {
  final size = cardKey.currentContext?.size;
  debugPrint('Высота: ${size?.height}');
});
```
Размер доступен после layout, поэтому используется post-frame callback.

### Задание 39. Предотвращение дублирования GlobalKey
**Решение:** ошибка возникает, если один и тот же экземпляр GlobalKey назначен двум одновременно находящимся в дереве виджетам. Исправление — создать отдельный ключ для каждого элемента или использовать локальные ValueKey.
```dart
final firstKey = GlobalKey();
final secondKey = GlobalKey();
// Два разных элемента получают разные ключи.
```

### Задание 40. Перемещение Stateful-виджета между родителями
**Решение:**
```dart
final playerKey = GlobalKey();
Widget player = VideoPlayerPanel(key: playerKey);
// В каждый момент времени VideoPlayerPanel с playerKey
// должен находиться только в одном месте дерева.
// При переносе используйте перемещение в одном кадре,
// например через Overlay/Stack и корректное удаление старого места.
```
GlobalKey позволяет сохранить State при переносе элемента в пределах одного дерева, если старое место освобождается в том же кадре. Для видеоплеера дополнительно освобождают контроллер в dispose только при окончательном закрытии.

## Блок 5. Scaffold и композиция виджетов

### Задание 41. Профиль с растягивающейся шапкой SliverAppBar
**Решение:**
```dart
Scaffold(body: CustomScrollView(slivers: [
  SliverAppBar(expandedHeight: 220, pinned: true,
    flexibleSpace: FlexibleSpaceBar(
      title: const Text('Профиль'),
      background: Image.network('https://picsum.photos/800/400',
        fit: BoxFit.cover))),
  SliverList(delegate: SliverChildBuilderDelegate(
    (context, i) => ListTile(title: Text('Пункт $i')),
    childCount: 30)),
]))
```

### Задание 42. Persistent BottomSheet для аудиоплеера
**Решение:**
```dart
Scaffold(
  body: const Center(child: Text('Список аудио')),
  bottomSheet: const SafeArea(child: ListTile(
    leading: Icon(Icons.music_note), title: Text('Сейчас играет'),
    trailing: Icon(Icons.pause))),
  bottomNavigationBar: BottomNavigationBar(items: const [
    BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Главная'),
    BottomNavigationBarItem(icon: Icon(Icons.library_music), label: 'Музыка'),
  ]),
)
```

### Задание 43. Две плавающие кнопки в ряд
**Решение:**
```dart
Scaffold(floatingActionButton: Row(
  mainAxisSize: MainAxisSize.min, children: [
    FloatingActionButton(heroTag: 'search', onPressed: () {},
      child: const Icon(Icons.search)),
    const SizedBox(width: 12),
    FloatingActionButton(heroTag: 'add', onPressed: () {},
      child: const Icon(Icons.add)),
]))
```
Для нескольких FAB задаются разные `heroTag`.

### Задание 44. Настройки с группированными секциями
**Решение:**
```dart
ListView(children: [
  Card(color: Colors.grey.shade100, child: const Column(children: [
    ListTile(title: Text('Уведомления'), leading: Icon(Icons.notifications)),
    ListTile(title: Text('Звук'), leading: Icon(Icons.volume_up)),
  ])),
  Card(color: Colors.grey.shade100, child: const Column(children: [
    ListTile(title: Text('Язык'), leading: Icon(Icons.language)),
    ListTile(title: Text('Тема'), leading: Icon(Icons.palette)),
  ])),
])
```

### Задание 45. AppBar с волнообразной границей
**Решение:** `AppBar.shape` принимает форму `ShapeBorder`, поэтому для волны создаётся собственный `ShapeBorder` или `ShapeDecoration` с пользовательским `Path`. Пример простого скругления:
```dart
AppBar(shape: const RoundedRectangleBorder(
  borderRadius: BorderRadius.vertical(
    bottom: Radius.circular(28))))
```
Для настоящей волны переопределяются `getOuterPath` и `paint` в собственном ShapeBorder.

### Задание 46. Оформление заказа с закреплённым подвалом
**Решение:**
```dart
Scaffold(
  body: ListView(children: const [
    ListTile(title: Text('Товар 1')),
    ListTile(title: Text('Товар 2')),
    ListTile(title: Text('Товар 3')),
  ]),
  bottomNavigationBar: SafeArea(child: Padding(
    padding: const EdgeInsets.all(16),
    child: Row(mainAxisAlignment: MainAxisAlignment.spaceBetween,
      children: [const Text('Итого: 2500 ₽'),
        ElevatedButton(onPressed: () {}, child: const Text('Оплатить'))]))),
)
```

### Задание 47. Полноэкранный загрузочный оверлей
**Решение:**
```dart
Stack(children: [
  const PageContent(),
  if (loading) Positioned.fill(child: ColoredBox(
    color: Colors.black45,
    child: const Center(child: CircularProgressIndicator()))),
])
```
Флаг `loading` меняется через `setState` до и после асинхронной операции.

### Задание 48. Drawer с анимацией профиля
**Решение:**
```dart
class ProfileDrawerHeader extends StatefulWidget {
  const ProfileDrawerHeader({super.key});
  @override State<ProfileDrawerHeader> createState() =>
    _ProfileDrawerHeaderState();
}
class _ProfileDrawerHeaderState extends State<ProfileDrawerHeader> {
  bool compact = false;
  @override Widget build(BuildContext context) => Column(children: [
    AnimatedContainer(duration: const Duration(milliseconds: 250),
      height: compact ? 55 : 130,
      child: CircleAvatar(radius: compact ? 22 : 48,
        child: const Icon(Icons.person))),
    TextButton(onPressed: () => setState(() => compact = !compact),
      child: const Text('Переключить профиль')),
  ]);
}
```
В реальном Drawer этот компонент размещается над пунктами меню; состояние переключается при выборе подменю.

### Задание 49. Вложенный Navigator внутри вкладки
**Решение:**
```dart
class CatalogTab extends StatelessWidget {
  const CatalogTab({super.key});
  @override Widget build(BuildContext context) => Navigator(
    onGenerateRoute: (settings) => MaterialPageRoute(
      builder: (_) => const CatalogHome()));
}
// Для перехода внутри вкладки вызывается Navigator.of(context)
// из контекста, находящегося внутри CatalogTab.
```
Каждая вкладка может иметь собственный Navigator и отдельный стек маршрутов.

### Задание 50. Комплексный экран мобильного банка
**Решение:** ниже приведён цельный пример композиции. Он использует Scaffold, градиентную шапку, PageView карт, быстрые действия, список операций, Dismissible и ValueKey.
```dart
class BankHome extends StatefulWidget {
  const BankHome({super.key});
  @override State<BankHome> createState() => _BankHomeState();
}
class _BankHomeState extends State<BankHome> {
  final operations = ['Покупка продуктов', 'Оплата связи', 'Перевод'];
  int cardIndex = 0;
  @override Widget build(BuildContext context) => Scaffold(
    appBar: AppBar(
      title: const Text('Мой банк'),
      flexibleSpace: Container(decoration: const BoxDecoration(
        gradient: LinearGradient(colors: [Colors.indigo, Colors.blue]))),
      actions: [IconButton(onPressed: () {},
        icon: const Badge(label: Text('2'), child: Icon(Icons.notifications)))],
    ),
    body: ListView(padding: const EdgeInsets.all(16), children: [
      SizedBox(height: 155, child: PageView.builder(
        itemCount: 3, onPageChanged: (i) => setState(() => cardIndex = i),
        itemBuilder: (context, i) => Card(
          color: Colors.indigo, child: Center(child: Text(
            'Карта ${i + 1} •••• ${1234 + i}',
            style: const TextStyle(color: Colors.white, fontSize: 20)))))),
      const SizedBox(height: 16),
      Row(mainAxisAlignment: MainAxisAlignment.spaceAround, children: [
        _Action(icon: Icons.send, title: 'Перевод'),
        _Action(icon: Icons.payment, title: 'Оплата'),
        _Action(icon: Icons.add, title: 'Пополнить'),
      ]),
      const SizedBox(height: 20),
      const Text('Последние операции',
        style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
      ...operations.map((op) => Dismissible(
        key: ValueKey(op),
        background: Container(color: Colors.green,
          alignment: Alignment.centerLeft,
          child: const Icon(Icons.replay, color: Colors.white)),
        secondaryBackground: Container(color: Colors.red,
          alignment: Alignment.centerRight,
          child: const Icon(Icons.delete, color: Colors.white)),
        confirmDismiss: (_) async => false,
        child: ListTile(leading: const Icon(Icons.receipt),
          title: Text(op), subtitle: const Text('Недавняя операция')))),
    ]),
  );
}
class _Action extends StatelessWidget {
  final IconData icon; final String title;
  const _Action({required this.icon, required this.title});
  @override Widget build(BuildContext context) => Column(children: [
    CircleAvatar(child: Icon(icon)), Text(title)]);
}
```
В этом фрагменте `confirmDismiss` возвращает false, чтобы показать основу жеста без удаления реальной операции. В готовом приложении обработчик должен открывать подтверждение повтора/удаления и обновлять список. Виджеты вынесены в отдельные компоненты, чтобы не перегружать экран.

---

## Итог

В работе рассмотрены три дерева Flutter, различия StatelessWidget и StatefulWidget, жизненный цикл State, безопасное использование BuildContext, назначение Keys и структура MaterialApp/Scaffold. Приведены решения пяти тематических блоков и всех 50 смешанных заданий. Для запуска примеров их нужно разместить в соответствующих классах Flutter-проекта; фрагменты, где используются `Timer`, `SystemUiOverlayStyle` или модели данных, требуют указанных импортов и объявлений.
