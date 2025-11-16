# 🖥️ Рендеринг сцены (Engine::Render)

## 📌 Описание
Рендер-пайплайн включает:
- view/projection  
- back-face culling  
- clipping  
- lighting  
- depth  
- rasterizer  

---

# 🎭 Use Cases

---

## 1️⃣ UC-01: Полный рендер сцены

### 🪜 Шаги  
1. Сформировать сцену  
2. Вызвать `engine.Render(scene)`  
3. На экран выводятся треугольники  

---

## 2️⃣ UC-02: Вывод через PixelCallback

### 🪜 Шаги  
1. Определить callback  
2. Передать его в Engine  
3. Render вызывает callback при каждом пикселе  

---

## 3️⃣ UC-03: Добавление света и пересчёт освещения

### 🪜 Шаги  
1. Добавить directional свет  
2. Вызвать Render()  
3. Освещенность перерисована  

