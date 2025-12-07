# 🧩 Структурная декомпозиция проекта (WBS)

## 📋 График распределения меток и мейлстоунов

![alt](https://github.com/LevStrukov/project/blob/main/graph.jpg)

## 📋 дорожная карта

![alt](https://github.com/LevStrukov/project/blob/main/%D0%B4%D0%BE%D1%80%D0%BE%D0%B6%D0%BD%D0%B0%D1%8F%20%D0%BA%D0%B0%D1%80%D1%82%D0%B0.png)

## 🎯 Дерево задач по спринтам

### 🟢 **Спринт MVP (Foundation)**

#### ⚙️ Core & Math
- [ ] **\[MVP-01\] Реализация базовых математических типов** `est: 3`
- [ ] **\[MVP-02\] Реализация утилитарных математических функций** `est: 2`

#### 📦 Object System
- [ ] **\[MVP-03\] Создание класса Triangle и Object** `est: 3`
- [ ] **\[MVP-04\] Реализация парсера .obj файлов** `est: 5`
- [ ] **\[MVP-05\] Реализация метода Object::UpdateTriangles()** `est: 3`

#### 🎥 Camera & Scene
- [ ] **\[MVP-06\] Реализация камеры и матрицы вида (LookAt)** `est: 5`
- [ ] **\[MVP-07\] Создание класса Scene** `est: 1`

#### 🖌️ Render Pipeline & Rasterizer
- [ ] **\[MVP-08\] Реализация основных этапов рендер-пайплайна** `est: 8`
- [ ] **\[MVP-09\] Реализация растеризатора и Depth Buffer** `est: 8`
- [ ] **\[MVP-10\] Реализация TriangleCallback** `est: 2`

#### 🧪 Testing & Demo
- [ ] **\[MVP-11\] Создание демо-сцены для MVP** `est: 3`

---

### 🔵 **Спринт Release 1 (Textures & Lights)**

#### 💡 Lighting
- [ ] **\[R1-01\] Расчет нормалей для треугольников** `est: 2`
- [ ] **\[R1-02\] Реализация Directional Light** `est: 5`

#### 🖼️ Textures
- [ ] **\[R1-03\] Улучшение парсера .obj для загрузки UV-координат** `est: 3`
- [ ] **\[R1-04\] Реализация перспективно-корректной текстуры** `est: 8`
- [ ] **\[R1-05\] Создание класса Texture и загрузка из bitmap** `est: 5`

#### 🎯 Collisions
- [ ] **\[R1-06\] Реализация Collider и SphereCollider** `est: 3`
- [ ] **\[R1-07\] Функция проверки столкновений** `est: 5`

---

### 🟣 **Спринт Release 2 (Advanced Features)**

#### 🚀 Performance & Optimizations
- [ ] **\[R2-01\] Добавление профайлера** `est: 3`
- [ ] **\[R2-02\] Многопоточность рендерера** `est: 13`

#### ✨ Graphics & Materials
- [ ] **\[R2-03\] Реализация Point Light и Spot Light** `est: 8`
- [ ] **\[R2-04\] Создание системы материалов** `est: 5`
- [ ] **\[R2-05\] Загрузка текстур из PNG/JPG** `est: 5`

#### 🛠️ Collisions & Tooling
- [ ] **\[R2-06\] Реализация AABB коллайдера** `est: 5`
- [ ] **\[R2-07\] Интерфейс Engine Settings** `est: 3`

---

### 📚 **Спринт Documentation & Polish**

#### 📖 Documentation
- [ ] **\[DOC-01\] Создание примера использования API** `est: 3`
- [ ] **\[DOC-02\] Документация по ключевым классам** `est: 5`

---

## 🏗️ Архитектурные модули

### 🔶 Math & Core
- vec3d, vec2d, mat4x4
- dot/cross, normalize, perspective division

### 🔶 Object System
- Object, Triangle, matModel
- OBJ parser, UpdateTriangles()

### 🔶 Scene
- Коллекция объектов
- Список источников света

### 🔶 Camera
- Position, Target, Up вектор
- Matrix_LookAt, управление камерой

### 🔶 Render Pipeline
1. View transform
2. Projection transform  
3. Back-face culling
4. Near-plane clipping
5. Triangle sorting
6. Screen projection
7. Boundary clipping
8. Rasterization

### 🔶 Rasterizer
- Scanline алгоритм
- Depth buffer
- PixelCallback

### 🔶 Lighting
- Directional light
- Нормали, dot lighting

### 🔶 Collision System
- Collider, SphereCollider
- collision detection

---

## 📊 Статус выполнения

**Overall Progress: 0%**

| Спринт | Всего задач | Выполнено | Прогресс |
|--------|-------------|-----------|----------|
| MVP | 11 | 0 | 0% |
| Release 1 | 7 | 0 | 0% |
| Release 2 | 7 | 0 | 0% |
| Documentation | 2 | 0 | 0% |

---

## 🔄 Жизненный цикл разработки

- **📘 Анализ** ✅ Завершено
- **🧩 Проектирование** ✅ Завершено  
- **💻 Разработка** 🟡 В процессе
- **🔬 Тестирование** ⚪ Не начато
- **📦 Внедрение** ⚪ Не начато
- **🛠️ Сопровождение** ⚪ Не начато

