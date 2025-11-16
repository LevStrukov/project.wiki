# 🧩 Структурная декомпозиция проекта (WBS)

Декомпозиция выполнена по трём осям:
1) этапы жизненного цикла разработки,  
2) архитектурные модули,  
3) продуктовые релизы (MVP → Full).

---

# 🌱 1. Декомпозиция по релизам (MVP → Full)

## 📦 1.1. MVP (минимально работоспособный продукт)

### 🔹 1.1.1. Основные модули MVP
- Парсер OBJ (вершины, UV, треугольники)
- Трансформации объектов (translate, rotate, scale)
- Матрицы: модель, вид, проекция
- Простейшая камера (позиция, цель)
- Basic Renderer:
  - back-face culling  
  - clipping по near plane  
  - screen projection  
- Растеризация без текстур
- Depth buffer (float)
- Callback API:
  - PixelCallback  
  - TriangleCallback  

---

## 🚀 1.2. Release 1 — Расширенная версия

### 🔹 1.2.1. Новые модули
- Textured rasterizer (перспективно-корректный UV)
- Источники света (directional)
- Нормали треугольников + dot lighting
- Несколько объектов в сцене
- Набор коллайдеров:
  - SphereCollider  
  - проверка пересечения объектов  
- Улучшенный Object::UpdateTriangles
- Улучшенный .obj loader (1 UV per vertex)

---

## 🏛️ 1.3. Release 2 — Полнофункциональная версия

### 🔹 1.3.1. Улучшения
- Несколько типов света (spot, point)  
- Многопоточность рендерера (опционально)  
- Расширенная система материалов  
- AABB-коллайдеры  
- Профайлер FPS / render time  
- Загрузка текстур из PNG/JPG  
- Интерфейс «Engine Settings»  

---

# 🧱 2. Декомпозиция по архитектурным модулям

## 🔶 2.1. Math & Core
- vec3d, vec2d  
- mat4x4  
- dot/cross  
- normalize  
- perspective division  
- utility interpolation  

---

## 🔶 2.2. Object System
- Object  
- Треугольники (triangle)  
- matModel  
- trisOriginal / tris  
- Загрузка OBJ  
- UpdateTriangles()  
- Применение transform'ов  

---

## 🔶 2.3. Scene
- Коллекция объектов  
- Список источников света  
- Обработка трансформаций сцены  

---

## 🔶 2.4. Camera
- Позиция камеры  
- Target (lookAt)  
- Up вектор  
- Matrix_LookAt  
- Управление камерой:
  - вращение  
  - движение  

---

## 🔶 2.5. Render Pipeline (Engine)
### Стадии пайплайна
1. View transform  
2. Projection transform  
3. Back-face culling  
4. Near-plane clipping  
5. Triangle sorting (z-sort)  
6. Screen projection  
7. Boundary clipping  
8. Rasterization  

---

## 🔶 2.6. Rasterizer
- Scanline алгоритм  
- Перспективно-корректные UV  
- Depth buffer  
- PixelCallback  

---

## 🔶 2.7. Lighting
- Directional light  
- Нормали  
- dot(normal, lightDir)  
- intensity clamp  

---

## 🔶 2.8. Collision System
- Collider (базовый)  
- SphereCollider  
- collision(Object, Object)  

---

# 🔧 3. Декомпозиция по этапам жизненного цикла

## 📘 3.1. Анализ
- Сбор требований  
- Разработка HLD  
- Проработка рендер-пайплайна  
- Декомпозиция модулей  

---

## 🧩 3.2. Проектирование
- Структура движка  
- Проектирование классов:  
  - Engine  
  - Object  
  - Camera  
  - Scene  
- Проектирование колбек-интерфейсов  

---

## 💻 3.3. Разработка
- Реализация Math  
- Реализация Object loader  
- Render Pipeline  
- Rasterizer  
- Collision system  
- Тестовые сцены  
- CI/CD (опционально)  

---

## 🔬 3.4. Тестирование
- Unit tests (Math)  
- Тесты загрузки OBJ  
- Тесты рендеринга  
- Тесты коллизий  
- Производительные тесты  

---

## 📦 3.5. Внедрение
- Использование в другом приложении  
- Примеры (samples)  
- Документация по API  

---

## 🛠️ 3.6. Сопровождение
- Исправление багов  
- Добавление новых возможностей  
- Оптимизации  

---

# 🌳 Дополнительно: визуальная структура (текстовое дерево)

## Уровень 1 (главные подсистемы)
- Math  
- Object System  
- Scene  
- Camera  
- Render Pipeline  
- Rasterizer  
- Lighting  
- Collisions  
- API Layer  
- Documentation & Samples  

## Уровень 2 (подсистемы)
- Object loader → OBJ parser / UpdateTriangles  
- Render pipeline → culling / clipping / sorting / projection  
- Rasterizer → UV / scanline / depth  
- Scene → objects / lights  
- Camera → position / rotation  
- Lighting → directional / intensity  
- Collisions → sphere / intersection  

