# DOM Manipulation
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** DOM, Document Object Model, selecting, modifying, creating, removing, traversing

---

## 1. Pendahuluan

```
DOCUMENT OBJECT MODEL (DOM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DOM adalah representasi terstruktur dari dokumen HTML.                │
│  JavaScript menggunakan DOM untuk MENGAKSES dan MENGUBAH halaman web.  │
│                                                                         │
│  HTML:                              DOM Tree:                          │
│  ┌─────────────────┐               ┌─────────────────────────────────┐ │
│  │ <html>          │               │           document              │ │
│  │   <head>        │               │              │                  │ │
│  │     <title>     │    →         │            html                 │ │
│  │   </head>       │               │           /    \                │ │
│  │   <body>        │               │        head    body             │ │
│  │     <h1>        │               │         │     /    \            │ │
│  │     <p>         │               │       title  h1     p           │ │
│  │   </body>       │               │         │    │      │           │ │
│  │ </html>         │               │       "..."  "..." "..."        │ │
│  └─────────────────┘               └─────────────────────────────────┘ │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami struktur DOM                                        │   │
│  │ • Memilih elemen dengan berbagai selector                      │   │
│  │ • Memodifikasi konten dan atribut                              │   │
│  │ • Mengubah style CSS via JavaScript                            │   │
│  │ • Membuat dan menghapus elemen                                 │   │
│  │ • Menavigasi DOM tree                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Selecting Elements

```
MEMILIH ELEMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SINGLE ELEMENT:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // getElementById - by ID (paling cepat)                       │   │
│  │  const header = document.getElementById('header');               │   │
│  │                                                                  │   │
│  │  // querySelector - by CSS selector (fleksibel) ⭐              │   │
│  │  const header = document.querySelector('#header');               │   │
│  │  const firstP = document.querySelector('p');                     │   │
│  │  const btn = document.querySelector('.btn-primary');             │   │
│  │  const input = document.querySelector('input[type="email"]');    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MULTIPLE ELEMENTS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // querySelectorAll - returns NodeList ⭐                      │   │
│  │  const allP = document.querySelectorAll('p');                    │   │
│  │  const items = document.querySelectorAll('.item');               │   │
│  │                                                                  │   │
│  │  // Loop NodeList                                               │   │
│  │  allP.forEach(p => console.log(p.textContent));                  │   │
│  │                                                                  │   │
│  │  // getElementsByClassName - returns HTMLCollection (live)      │   │
│  │  const items = document.getElementsByClassName('item');          │   │
│  │                                                                  │   │
│  │  // getElementsByTagName - returns HTMLCollection (live)        │   │
│  │  const divs = document.getElementsByTagName('div');              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBEDAAN NodeList vs HTMLCollection:                                 │
│  ┌───────────────────────┬─────────────────────────────────────────┐   │
│  │     NodeList          │     HTMLCollection                      │   │
│  ├───────────────────────┼─────────────────────────────────────────┤   │
│  │ querySelectorAll      │ getElementsBy*                         │   │
│  │ Static (snapshot)     │ Live (auto-update)                     │   │
│  │ Punya forEach         │ Tidak punya forEach                    │   │
│  └───────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH CSS SELECTORS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  document.querySelector('#id')           // ID                  │   │
│  │  document.querySelector('.class')        // Class               │   │
│  │  document.querySelector('div')           // Tag                 │   │
│  │  document.querySelector('div.class')     // Tag + class         │   │
│  │  document.querySelector('ul li')         // Descendant          │   │
│  │  document.querySelector('ul > li')       // Direct child        │   │
│  │  document.querySelector('li:first-child')// Pseudo-class        │   │
│  │  document.querySelector('[data-id]')     // Attribute           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Modifying Content

```
MENGUBAH KONTEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEXT CONTENT:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const heading = document.querySelector('h1');                   │   │
│  │                                                                  │   │
│  │  // textContent - teks murni (termasuk hidden)                  │   │
│  │  console.log(heading.textContent);                               │   │
│  │  heading.textContent = 'New Title';                              │   │
│  │                                                                  │   │
│  │  // innerText - teks yang terlihat saja                         │   │
│  │  console.log(heading.innerText);                                 │   │
│  │  heading.innerText = 'New Title';                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HTML CONTENT:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const container = document.querySelector('#container');         │   │
│  │                                                                  │   │
│  │  // innerHTML - baca/tulis HTML ⚠️ XSS risk dengan user input  │   │
│  │  console.log(container.innerHTML);                               │   │
│  │  container.innerHTML = '<p>New <strong>content</strong></p>';    │   │
│  │                                                                  │   │
│  │  // Menambahkan HTML                                            │   │
│  │  container.innerHTML += '<p>Added paragraph</p>';                │   │
│  │                                                                  │   │
│  │  // outerHTML - termasuk elemen itu sendiri                     │   │
│  │  console.log(container.outerHTML);                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VALUE (untuk form elements):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const input = document.querySelector('#username');              │   │
│  │  const select = document.querySelector('#country');              │   │
│  │  const textarea = document.querySelector('#message');            │   │
│  │                                                                  │   │
│  │  // Membaca nilai                                               │   │
│  │  console.log(input.value);                                       │   │
│  │  console.log(select.value);                                      │   │
│  │  console.log(textarea.value);                                    │   │
│  │                                                                  │   │
│  │  // Mengubah nilai                                              │   │
│  │  input.value = 'John Doe';                                       │   │
│  │  select.value = 'ID';                                            │   │
│  │  textarea.value = 'Hello World!';                                │   │
│  │                                                                  │   │
│  │  // Checkbox & Radio                                            │   │
│  │  const checkbox = document.querySelector('#agree');              │   │
│  │  console.log(checkbox.checked);  // true/false                  │   │
│  │  checkbox.checked = true;                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Modifying Attributes

```
MENGUBAH ATRIBUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATTRIBUTE METHODS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const link = document.querySelector('a');                       │   │
│  │  const img = document.querySelector('img');                      │   │
│  │                                                                  │   │
│  │  // getAttribute - membaca atribut                              │   │
│  │  console.log(link.getAttribute('href'));                         │   │
│  │  console.log(img.getAttribute('src'));                           │   │
│  │                                                                  │   │
│  │  // setAttribute - mengubah/menambah atribut                    │   │
│  │  link.setAttribute('href', 'https://google.com');                │   │
│  │  link.setAttribute('target', '_blank');                          │   │
│  │  img.setAttribute('alt', 'Description');                         │   │
│  │                                                                  │   │
│  │  // hasAttribute - cek apakah ada                               │   │
│  │  console.log(link.hasAttribute('target'));  // true/false       │   │
│  │                                                                  │   │
│  │  // removeAttribute - hapus atribut                             │   │
│  │  link.removeAttribute('target');                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIRECT PROPERTY ACCESS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Beberapa atribut bisa diakses langsung                      │   │
│  │  link.href = 'https://example.com';                              │   │
│  │  img.src = 'new-image.jpg';                                      │   │
│  │  img.alt = 'New alt text';                                       │   │
│  │  input.id = 'newId';                                             │   │
│  │  input.disabled = true;                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA ATTRIBUTES:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- HTML -->                                                  │   │
│  │  <div id="user" data-id="123" data-user-name="Andi"></div>       │   │
│  │                                                                  │   │
│  │  // JavaScript - menggunakan dataset                            │   │
│  │  const user = document.querySelector('#user');                   │   │
│  │                                                                  │   │
│  │  // Membaca (camelCase untuk multi-word)                        │   │
│  │  console.log(user.dataset.id);        // "123"                  │   │
│  │  console.log(user.dataset.userName);  // "Andi"                 │   │
│  │                                                                  │   │
│  │  // Mengubah                                                    │   │
│  │  user.dataset.id = "456";                                        │   │
│  │  user.dataset.role = "admin";  // menambah data-role            │   │
│  │                                                                  │   │
│  │  // Menghapus                                                   │   │
│  │  delete user.dataset.role;                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Modifying Classes & Styles

```
MENGUBAH CLASS DAN STYLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  classList (RECOMMENDED):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const box = document.querySelector('.box');                     │   │
│  │                                                                  │   │
│  │  // add - tambah class                                          │   │
│  │  box.classList.add('active');                                    │   │
│  │  box.classList.add('highlighted', 'visible');  // multiple      │   │
│  │                                                                  │   │
│  │  // remove - hapus class                                        │   │
│  │  box.classList.remove('hidden');                                 │   │
│  │                                                                  │   │
│  │  // toggle - tambah/hapus                                       │   │
│  │  box.classList.toggle('active');       // toggle on/off         │   │
│  │  box.classList.toggle('dark', true);   // force add             │   │
│  │  box.classList.toggle('dark', false);  // force remove          │   │
│  │                                                                  │   │
│  │  // contains - cek apakah ada                                   │   │
│  │  if (box.classList.contains('active')) {                         │   │
│  │    console.log('Box is active');                                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // replace - ganti class                                       │   │
│  │  box.classList.replace('old-class', 'new-class');                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INLINE STYLES (via style property):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const box = document.querySelector('.box');                     │   │
│  │                                                                  │   │
│  │  // Set individual style (camelCase!)                           │   │
│  │  box.style.color = 'red';                                        │   │
│  │  box.style.backgroundColor = '#f0f0f0';   // background-color   │   │
│  │  box.style.fontSize = '20px';             // font-size          │   │
│  │  box.style.marginTop = '10px';            // margin-top         │   │
│  │  box.style.display = 'none';                                     │   │
│  │                                                                  │   │
│  │  // Set multiple styles                                         │   │
│  │  box.style.cssText = 'color: red; font-size: 20px;';             │   │
│  │                                                                  │   │
│  │  // Get computed style (termasuk CSS dari stylesheet)           │   │
│  │  const styles = getComputedStyle(box);                           │   │
│  │  console.log(styles.width);                                      │   │
│  │  console.log(styles.backgroundColor);                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ⭐ BEST PRACTICE:                                                     │
│  Gunakan classList untuk toggle class, bukan inline styles.           │
│  Definisikan style di CSS, toggle via class.                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Creating Elements

```
MEMBUAT ELEMEN BARU

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP BY STEP:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // 1. Create element                                           │   │
│  │  const newDiv = document.createElement('div');                   │   │
│  │                                                                  │   │
│  │  // 2. Add content                                              │   │
│  │  newDiv.textContent = 'Hello World!';                            │   │
│  │  // atau                                                        │   │
│  │  newDiv.innerHTML = '<strong>Hello</strong> World!';             │   │
│  │                                                                  │   │
│  │  // 3. Add attributes/classes                                   │   │
│  │  newDiv.id = 'greeting';                                         │   │
│  │  newDiv.classList.add('card', 'highlight');                      │   │
│  │  newDiv.setAttribute('data-id', '123');                          │   │
│  │                                                                  │   │
│  │  // 4. Append to DOM                                            │   │
│  │  document.body.appendChild(newDiv);                              │   │
│  │  // atau ke elemen spesifik                                     │   │
│  │  const container = document.querySelector('#container');         │   │
│  │  container.appendChild(newDiv);                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INSERT METHODS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const parent = document.querySelector('#parent');               │   │
│  │  const newEl = document.createElement('div');                    │   │
│  │  const refEl = document.querySelector('#reference');             │   │
│  │                                                                  │   │
│  │  // appendChild - di akhir                                      │   │
│  │  parent.appendChild(newEl);                                      │   │
│  │                                                                  │   │
│  │  // insertBefore - sebelum elemen tertentu                      │   │
│  │  parent.insertBefore(newEl, refEl);                              │   │
│  │                                                                  │   │
│  │  // Modern methods (lebih fleksibel) ⭐                         │   │
│  │  parent.append(newEl);           // di akhir (bisa multiple)    │   │
│  │  parent.prepend(newEl);          // di awal                     │   │
│  │  refEl.before(newEl);            // sebelum refEl               │   │
│  │  refEl.after(newEl);             // setelah refEl               │   │
│  │                                                                  │   │
│  │  // insertAdjacentHTML - insert HTML string                     │   │
│  │  parent.insertAdjacentHTML('beforeend', '<p>New</p>');           │   │
│  │  // positions: beforebegin, afterbegin, beforeend, afterend     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LENGKAP:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Membuat card                                                │   │
│  │  function createCard(title, content) {                           │   │
│  │    const card = document.createElement('div');                   │   │
│  │    card.classList.add('card');                                   │   │
│  │                                                                  │   │
│  │    const h3 = document.createElement('h3');                      │   │
│  │    h3.textContent = title;                                       │   │
│  │                                                                  │   │
│  │    const p = document.createElement('p');                        │   │
│  │    p.textContent = content;                                      │   │
│  │                                                                  │   │
│  │    card.append(h3, p);                                           │   │
│  │    return card;                                                  │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  const container = document.querySelector('#cards');             │   │
│  │  container.append(createCard('Title 1', 'Content 1'));           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Removing & Replacing Elements

```
MENGHAPUS DAN MENGGANTI ELEMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REMOVING ELEMENTS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const element = document.querySelector('#toRemove');            │   │
│  │                                                                  │   │
│  │  // Modern: remove() ⭐                                         │   │
│  │  element.remove();                                               │   │
│  │                                                                  │   │
│  │  // Old way: removeChild()                                      │   │
│  │  element.parentNode.removeChild(element);                        │   │
│  │                                                                  │   │
│  │  // Remove all children                                         │   │
│  │  const parent = document.querySelector('#parent');               │   │
│  │  parent.innerHTML = '';  // Cara cepat tapi kurang efisien      │   │
│  │                                                                  │   │
│  │  // Atau loop                                                   │   │
│  │  while (parent.firstChild) {                                     │   │
│  │    parent.removeChild(parent.firstChild);                        │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Modern: replaceChildren() ⭐                                │   │
│  │  parent.replaceChildren();  // Remove all                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REPLACING ELEMENTS:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const oldEl = document.querySelector('#old');                   │   │
│  │  const newEl = document.createElement('div');                    │   │
│  │  newEl.textContent = 'New Element';                              │   │
│  │                                                                  │   │
│  │  // Modern: replaceWith() ⭐                                    │   │
│  │  oldEl.replaceWith(newEl);                                       │   │
│  │                                                                  │   │
│  │  // Old way: replaceChild()                                     │   │
│  │  oldEl.parentNode.replaceChild(newEl, oldEl);                    │   │
│  │                                                                  │   │
│  │  // Replace children                                            │   │
│  │  parent.replaceChildren(child1, child2, child3);                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLONING ELEMENTS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const original = document.querySelector('.template');           │   │
│  │                                                                  │   │
│  │  // Shallow clone (tanpa children)                              │   │
│  │  const clone1 = original.cloneNode(false);                       │   │
│  │                                                                  │   │
│  │  // Deep clone (dengan semua children)                          │   │
│  │  const clone2 = original.cloneNode(true);                        │   │
│  │                                                                  │   │
│  │  document.body.appendChild(clone2);                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. DOM Traversal

```
NAVIGASI DOM TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PARENT, CHILDREN, SIBLINGS:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      [parent]                                   │   │
│  │                         │                                       │   │
│  │    [prevSibling] ← [element] → [nextSibling]                    │   │
│  │                         │                                       │   │
│  │               ┌────────┼────────┐                               │   │
│  │          [firstChild] ... [lastChild]                           │   │
│  │                    [children]                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRAVERSE METHODS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const el = document.querySelector('.current');                  │   │
│  │                                                                  │   │
│  │  // Parent                                                      │   │
│  │  el.parentNode;          // Parent node (any node)              │   │
│  │  el.parentElement;       // Parent element only                 │   │
│  │  el.closest('.wrapper'); // Closest ancestor matching selector  │   │
│  │                                                                  │   │
│  │  // Children                                                    │   │
│  │  el.childNodes;          // All nodes (incl. text, comments)    │   │
│  │  el.children;            // Element children only ⭐            │   │
│  │  el.firstChild;          // First node                          │   │
│  │  el.firstElementChild;   // First element child ⭐              │   │
│  │  el.lastChild;           // Last node                           │   │
│  │  el.lastElementChild;    // Last element child ⭐               │   │
│  │                                                                  │   │
│  │  // Siblings                                                    │   │
│  │  el.previousSibling;            // Previous node                │   │
│  │  el.previousElementSibling;     // Previous element ⭐          │   │
│  │  el.nextSibling;                // Next node                    │   │
│  │  el.nextElementSibling;         // Next element ⭐              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PRAKTIS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Loop semua children                                         │   │
│  │  const parent = document.querySelector('#list');                 │   │
│  │  for (const child of parent.children) {                          │   │
│  │    console.log(child.textContent);                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Cari parent dengan class tertentu                           │   │
│  │  const btn = document.querySelector('.delete-btn');              │   │
│  │  const card = btn.closest('.card');  // parent .card            │   │
│  │                                                                  │   │
│  │  // Get all siblings                                            │   │
│  │  function getSiblings(el) {                                      │   │
│  │    return [...el.parentElement.children].filter(c => c !== el);  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Contoh Praktis

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Todo List</title>
    <style>
        .completed { text-decoration: line-through; color: gray; }
        .hidden { display: none; }
    </style>
</head>
<body>
    <h1>Todo List</h1>
    <input type="text" id="todoInput" placeholder="Add new todo">
    <button id="addBtn">Add</button>
    <ul id="todoList"></ul>

    <script>
        const input = document.querySelector('#todoInput');
        const addBtn = document.querySelector('#addBtn');
        const list = document.querySelector('#todoList');

        // Add todo
        addBtn.addEventListener('click', () => {
            const text = input.value.trim();
            if (!text) return;

            // Create new todo item
            const li = document.createElement('li');
            li.innerHTML = `
                <span class="todo-text">${text}</span>
                <button class="complete-btn">✓</button>
                <button class="delete-btn">✕</button>
            `;

            // Complete button
            li.querySelector('.complete-btn').addEventListener('click', () => {
                li.querySelector('.todo-text').classList.toggle('completed');
            });

            // Delete button
            li.querySelector('.delete-btn').addEventListener('click', () => {
                li.remove();
            });

            list.appendChild(li);
            input.value = '';
            input.focus();
        });

        // Enter key to add
        input.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') addBtn.click();
        });
    </script>
</body>
</html>
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 8

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DOM = Document Object Model                                           │
│  Representasi HTML sebagai tree of objects                             │
│                                                                         │
│  SELECTING:                                                            │
│  • querySelector / querySelectorAll ⭐                                 │
│  • getElementById, getElementsByClassName                              │
│                                                                         │
│  MODIFYING CONTENT:                                                    │
│  • textContent, innerText, innerHTML                                  │
│  • value (untuk form inputs)                                          │
│                                                                         │
│  MODIFYING ATTRIBUTES:                                                 │
│  • getAttribute, setAttribute, removeAttribute                        │
│  • dataset untuk data-* attributes                                    │
│                                                                         │
│  MODIFYING CLASSES/STYLES:                                             │
│  • classList.add, remove, toggle, contains ⭐                         │
│  • style.property untuk inline styles                                 │
│                                                                         │
│  CREATING/REMOVING:                                                    │
│  • createElement, append, prepend, remove ⭐                          │
│  • insertBefore, replaceWith, cloneNode                              │
│                                                                         │
│  TRAVERSAL:                                                            │
│  • parentElement, children, closest ⭐                                │
│  • previousElementSibling, nextElementSibling                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Dynamic List
Buat list yang bisa ditambah dan dihapus item-nya.

### Latihan 2: Toggle Dark Mode
Buat tombol untuk toggle dark/light mode menggunakan classList.

### Latihan 3: Tab Component
Buat komponen tabs yang menampilkan konten berbeda saat tab diklik.

---

## 12. Referensi

1. MDN Web Docs. "Document Object Model (DOM)."
2. JavaScript.info. "Document."
3. W3Schools. "JavaScript HTML DOM."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**JavaScript Events**
- Event listeners
- Event types (click, submit, keyboard)
- Event object
- Event propagation
