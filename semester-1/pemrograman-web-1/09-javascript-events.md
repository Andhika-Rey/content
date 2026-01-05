# JavaScript Events
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** events, event listener, click, submit, keyboard, mouse, event object, bubbling, delegation

---

## 1. Pendahuluan

```
JAVASCRIPT EVENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Events adalah AKSI atau KEJADIAN yang terjadi di browser.             │
│  JavaScript bisa MENDETEKSI dan MERESPONS events tersebut.             │
│                                                                         │
│  CONTOH EVENTS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  USER EVENTS:                                                   │   │
│  │  • Klik tombol                                                 │   │
│  │  • Ketik di input                                              │   │
│  │  • Hover mouse                                                 │   │
│  │  • Submit form                                                 │   │
│  │  • Scroll halaman                                              │   │
│  │                                                                  │   │
│  │  BROWSER EVENTS:                                                │   │
│  │  • Halaman selesai load                                        │   │
│  │  • Window di-resize                                            │   │
│  │  • Error terjadi                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep event-driven programming                     │   │
│  │ • Menggunakan addEventListener                                 │   │
│  │ • Menangani berbagai jenis event                               │   │
│  │ • Memahami event object                                        │   │
│  │ • Menguasai event bubbling dan delegation                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Menambahkan Event Listener

```
EVENT LISTENERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  3 CARA MENANGANI EVENTS:                                              │
│                                                                         │
│  1. INLINE HTML (tidak direkomendasikan):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <button onclick="alert('Clicked!')">Click</button>             │   │
│  │  <input onchange="validate(this)">                              │   │
│  │                                                                  │   │
│  │  ❌ Mixing HTML & JS, sulit di-maintain                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DOM PROPERTY:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const btn = document.querySelector('#btn');                     │   │
│  │  btn.onclick = function() {                                      │   │
│  │    alert('Clicked!');                                            │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  │  ⚠️ Hanya bisa 1 handler per event                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. addEventListener (RECOMMENDED) ⭐:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const btn = document.querySelector('#btn');                     │   │
│  │                                                                  │   │
│  │  btn.addEventListener('click', function() {                      │   │
│  │    alert('Clicked!');                                            │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Dengan arrow function                                       │   │
│  │  btn.addEventListener('click', () => {                           │   │
│  │    console.log('Button clicked');                                │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Dengan named function (bisa di-remove)                      │   │
│  │  function handleClick() {                                        │   │
│  │    console.log('Clicked');                                       │   │
│  │  }                                                              │   │
│  │  btn.addEventListener('click', handleClick);                     │   │
│  │                                                                  │   │
│  │  ✅ Bisa multiple handlers                                     │   │
│  │  ✅ Bisa di-remove                                             │   │
│  │  ✅ Lebih banyak opsi                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGHAPUS EVENT LISTENER:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Harus pakai named function (bukan anonymous)                │   │
│  │  function handleClick() {                                        │   │
│  │    console.log('Clicked');                                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  btn.addEventListener('click', handleClick);                     │   │
│  │  btn.removeEventListener('click', handleClick);                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Event Object

```
EVENT OBJECT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Setiap event handler menerima EVENT OBJECT dengan info tentang event. │
│                                                                         │
│  MENGAKSES EVENT OBJECT:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  btn.addEventListener('click', function(event) {                 │   │
│  │    console.log(event);       // Event object                    │   │
│  │    console.log(event.type);  // "click"                         │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Atau singkat dengan 'e'                                     │   │
│  │  btn.addEventListener('click', (e) => {                          │   │
│  │    console.log(e.target);                                        │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON PROPERTIES:                                                    │
│  ┌─────────────────────┬───────────────────────────────────────────┐   │
│  │    Property         │  Penjelasan                               │   │
│  ├─────────────────────┼───────────────────────────────────────────┤   │
│  │ e.type              │  Jenis event ("click", "submit", dll)    │   │
│  │ e.target            │  Elemen yang trigger event               │   │
│  │ e.currentTarget     │  Elemen yang punya listener              │   │
│  │ e.timeStamp         │  Waktu event terjadi                     │   │
│  │ e.preventDefault()  │  Mencegah default behavior               │   │
│  │ e.stopPropagation() │  Menghentikan bubbling                   │   │
│  └─────────────────────┴───────────────────────────────────────────┘   │
│                                                                         │
│  TARGET vs CURRENTTARGET:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <div id="parent">                                              │   │
│  │    <button id="child">Click</button>                            │   │
│  │  </div>                                                         │   │
│  │                                                                  │   │
│  │  document.querySelector('#parent').addEventListener('click',     │   │
│  │    (e) => {                                                      │   │
│  │      console.log(e.target);        // button (yang diklik)      │   │
│  │      console.log(e.currentTarget); // div (yang punya listener) │   │
│  │    }                                                            │   │
│  │  );                                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  preventDefault():                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Mencegah link navigasi                                      │   │
│  │  link.addEventListener('click', (e) => {                         │   │
│  │    e.preventDefault();                                           │   │
│  │    console.log('Link clicked but not navigating');               │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Mencegah form submit                                        │   │
│  │  form.addEventListener('submit', (e) => {                        │   │
│  │    e.preventDefault();                                           │   │
│  │    // Handle form data with JavaScript                          │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Mouse Events

```
MOUSE EVENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS MOUSE EVENTS:                                                   │
│  ┌─────────────────────┬───────────────────────────────────────────┐   │
│  │    Event            │  Kapan Terjadi                            │   │
│  ├─────────────────────┼───────────────────────────────────────────┤   │
│  │ click               │  Klik kiri                                │   │
│  │ dblclick            │  Double click                             │   │
│  │ contextmenu         │  Klik kanan                               │   │
│  │ mousedown           │  Tombol mouse ditekan                     │   │
│  │ mouseup             │  Tombol mouse dilepas                     │   │
│  │ mousemove           │  Mouse bergerak                           │   │
│  │ mouseenter          │  Mouse masuk elemen                       │   │
│  │ mouseleave          │  Mouse keluar elemen                      │   │
│  │ mouseover           │  Mouse over (termasuk children)           │   │
│  │ mouseout            │  Mouse out (termasuk children)            │   │
│  └─────────────────────┴───────────────────────────────────────────┘   │
│                                                                         │
│  MOUSE EVENT PROPERTIES:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  element.addEventListener('click', (e) => {                      │   │
│  │    // Posisi relatif ke viewport                                │   │
│  │    console.log(e.clientX, e.clientY);                            │   │
│  │                                                                  │   │
│  │    // Posisi relatif ke halaman (termasuk scroll)               │   │
│  │    console.log(e.pageX, e.pageY);                                │   │
│  │                                                                  │   │
│  │    // Posisi relatif ke layar                                   │   │
│  │    console.log(e.screenX, e.screenY);                            │   │
│  │                                                                  │   │
│  │    // Tombol modifier                                           │   │
│  │    console.log(e.ctrlKey);   // Ctrl ditekan?                   │   │
│  │    console.log(e.shiftKey);  // Shift ditekan?                  │   │
│  │    console.log(e.altKey);    // Alt ditekan?                    │   │
│  │                                                                  │   │
│  │    // Tombol mouse yang diklik                                  │   │
│  │    console.log(e.button);    // 0=kiri, 1=tengah, 2=kanan       │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PRAKTIS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Hover effect                                                │   │
│  │  const card = document.querySelector('.card');                   │   │
│  │                                                                  │   │
│  │  card.addEventListener('mouseenter', () => {                     │   │
│  │    card.classList.add('hovered');                                │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  card.addEventListener('mouseleave', () => {                     │   │
│  │    card.classList.remove('hovered');                             │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Track mouse position                                        │   │
│  │  document.addEventListener('mousemove', (e) => {                 │   │
│  │    console.log(`X: ${e.clientX}, Y: ${e.clientY}`);              │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Keyboard Events

```
KEYBOARD EVENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS KEYBOARD EVENTS:                                                │
│  ┌─────────────────────┬───────────────────────────────────────────┐   │
│  │    Event            │  Kapan Terjadi                            │   │
│  ├─────────────────────┼───────────────────────────────────────────┤   │
│  │ keydown             │  Tombol ditekan (termasuk repeat)        │   │
│  │ keyup               │  Tombol dilepas                          │   │
│  │ keypress            │  ⚠️ Deprecated, jangan gunakan           │   │
│  └─────────────────────┴───────────────────────────────────────────┘   │
│                                                                         │
│  KEY PROPERTIES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  document.addEventListener('keydown', (e) => {                   │   │
│  │    console.log(e.key);       // "a", "Enter", "ArrowUp"         │   │
│  │    console.log(e.code);      // "KeyA", "Enter", "ArrowUp"      │   │
│  │                                                                  │   │
│  │    // Modifier keys                                             │   │
│  │    console.log(e.ctrlKey);   // Ctrl ditekan?                   │   │
│  │    console.log(e.shiftKey);  // Shift ditekan?                  │   │
│  │    console.log(e.altKey);    // Alt ditekan?                    │   │
│  │    console.log(e.metaKey);   // Cmd (Mac) / Win key             │   │
│  │                                                                  │   │
│  │    console.log(e.repeat);    // Key held down?                  │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  key vs code:                                                          │
│  ┌───────────────────────┬─────────────────────────────────────────┐   │
│  │        key            │          code                           │   │
│  ├───────────────────────┼─────────────────────────────────────────┤   │
│  │ Karakter yang dihasilkan │ Lokasi fisik tombol                 │   │
│  │ "a" atau "A"          │ "KeyA" (selalu sama)                   │   │
│  │ Layout-dependent      │ Layout-independent                     │   │
│  └───────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PRAKTIS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Keyboard shortcuts                                          │   │
│  │  document.addEventListener('keydown', (e) => {                   │   │
│  │    // Ctrl+S untuk save                                         │   │
│  │    if (e.ctrlKey && e.key === 's') {                             │   │
│  │      e.preventDefault();                                         │   │
│  │      saveDocument();                                             │   │
│  │    }                                                            │   │
│  │                                                                  │   │
│  │    // Escape untuk close modal                                  │   │
│  │    if (e.key === 'Escape') {                                     │   │
│  │      closeModal();                                               │   │
│  │    }                                                            │   │
│  │                                                                  │   │
│  │    // Arrow keys untuk navigasi                                 │   │
│  │    if (e.key === 'ArrowUp') moveUp();                            │   │
│  │    if (e.key === 'ArrowDown') moveDown();                        │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Input: enter untuk submit                                   │   │
│  │  input.addEventListener('keydown', (e) => {                      │   │
│  │    if (e.key === 'Enter') {                                      │   │
│  │      submitForm();                                               │   │
│  │    }                                                            │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Form Events

```
FORM EVENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS FORM EVENTS:                                                    │
│  ┌─────────────────────┬───────────────────────────────────────────┐   │
│  │    Event            │  Kapan Terjadi                            │   │
│  ├─────────────────────┼───────────────────────────────────────────┤   │
│  │ submit              │  Form di-submit                          │   │
│  │ reset               │  Form di-reset                           │   │
│  │ input               │  Nilai input berubah (real-time) ⭐      │   │
│  │ change              │  Nilai berubah & fokus keluar            │   │
│  │ focus               │  Elemen mendapat fokus                   │   │
│  │ blur                │  Elemen kehilangan fokus                 │   │
│  │ invalid             │  Validasi gagal                          │   │
│  └─────────────────────┴───────────────────────────────────────────┘   │
│                                                                         │
│  FORM SUBMIT:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const form = document.querySelector('#myForm');                 │   │
│  │                                                                  │   │
│  │  form.addEventListener('submit', (e) => {                        │   │
│  │    e.preventDefault();  // Mencegah reload halaman              │   │
│  │                                                                  │   │
│  │    // Ambil data form                                           │   │
│  │    const formData = new FormData(form);                          │   │
│  │    console.log(formData.get('username'));                        │   │
│  │    console.log(formData.get('email'));                           │   │
│  │                                                                  │   │
│  │    // Atau akses langsung                                       │   │
│  │    console.log(form.username.value);                             │   │
│  │    console.log(form.email.value);                                │   │
│  │                                                                  │   │
│  │    // Kirim dengan fetch                                        │   │
│  │    fetch('/api/submit', {                                        │   │
│  │      method: 'POST',                                             │   │
│  │      body: formData                                              │   │
│  │    });                                                          │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INPUT vs CHANGE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const input = document.querySelector('#search');                │   │
│  │                                                                  │   │
│  │  // input: fires on every keystroke (real-time)                 │   │
│  │  input.addEventListener('input', (e) => {                        │   │
│  │    console.log('Typing:', e.target.value);                       │   │
│  │    // Live search, character counter, dll                      │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // change: fires when input loses focus                        │   │
│  │  input.addEventListener('change', (e) => {                       │   │
│  │    console.log('Changed to:', e.target.value);                   │   │
│  │    // Save to database, validation on blur                     │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FOCUS & BLUR:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const input = document.querySelector('#email');                 │   │
│  │                                                                  │   │
│  │  input.addEventListener('focus', () => {                         │   │
│  │    input.classList.add('focused');                               │   │
│  │    showTooltip('Enter your email');                              │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  input.addEventListener('blur', () => {                          │   │
│  │    input.classList.remove('focused');                            │   │
│  │    validateEmail(input.value);                                   │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Event Bubbling & Capturing

```
EVENT PROPAGATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Event berjalan melalui 3 fase:                                        │
│                                                                         │
│       CAPTURING          TARGET          BUBBLING                      │
│          ↓                 │                ↑                          │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │ document                                                          │ │
│  │   └─ html                                                         │ │
│  │        └─ body                                                    │ │
│  │             └─ div#parent                                         │ │
│  │                  └─ button#child  ← CLICK HERE                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  1. CAPTURING: document → html → body → parent → child                 │
│  2. TARGET: child (elemen yang diklik)                                 │
│  3. BUBBLING: child → parent → body → html → document                  │
│                                                                         │
│  DEFAULT = BUBBLING:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <div id="parent">                                              │   │
│  │    <button id="child">Click me</button>                         │   │
│  │  </div>                                                         │   │
│  │                                                                  │   │
│  │  document.querySelector('#parent').addEventListener('click',     │   │
│  │    () => console.log('Parent clicked')                           │   │
│  │  );                                                             │   │
│  │  document.querySelector('#child').addEventListener('click',      │   │
│  │    () => console.log('Child clicked')                            │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  // Klik button: "Child clicked" lalu "Parent clicked"          │   │
│  │  // Event "bubbles up" dari child ke parent                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STOP PROPAGATION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  child.addEventListener('click', (e) => {                        │   │
│  │    e.stopPropagation();  // Menghentikan bubbling               │   │
│  │    console.log('Only child!');                                   │   │
│  │  });                                                            │   │
│  │  // Sekarang parent tidak akan menerima event                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CAPTURING (optional):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Argument ke-3: { capture: true }                            │   │
│  │  parent.addEventListener('click', () => {                        │   │
│  │    console.log('Parent (capturing)');                            │   │
│  │  }, { capture: true });                                          │   │
│  │                                                                  │   │
│  │  // Atau shorthand                                              │   │
│  │  parent.addEventListener('click', handler, true);                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Event Delegation

```
EVENT DELEGATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Event Delegation = Pasang SATU listener di parent, tangani children.  │
│  Lebih efisien daripada pasang listener di setiap child.               │
│                                                                         │
│  MASALAH TANPA DELEGATION:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // ❌ Tidak efisien - listener di setiap item                 │   │
│  │  document.querySelectorAll('.item').forEach(item => {            │   │
│  │    item.addEventListener('click', handleClick);                  │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // ❌ Item baru tidak punya listener                          │   │
│  │  const newItem = document.createElement('li');                   │   │
│  │  list.appendChild(newItem);  // Tidak bisa diklik!              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DENGAN DELEGATION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // ✅ Satu listener di parent                                 │   │
│  │  const list = document.querySelector('#todoList');               │   │
│  │                                                                  │   │
│  │  list.addEventListener('click', (e) => {                         │   │
│  │    // Cek apakah yang diklik adalah item                        │   │
│  │    if (e.target.classList.contains('item')) {                    │   │
│  │      console.log('Item clicked:', e.target.textContent);         │   │
│  │    }                                                            │   │
│  │                                                                  │   │
│  │    // Atau cek tag                                              │   │
│  │    if (e.target.tagName === 'LI') {                              │   │
│  │      e.target.classList.toggle('completed');                     │   │
│  │    }                                                            │   │
│  │                                                                  │   │
│  │    // Delete button                                             │   │
│  │    if (e.target.classList.contains('delete-btn')) {              │   │
│  │      e.target.closest('li').remove();                            │   │
│  │    }                                                            │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // ✅ Item baru otomatis bisa diklik!                         │   │
│  │  const newItem = document.createElement('li');                   │   │
│  │  newItem.classList.add('item');                                  │   │
│  │  list.appendChild(newItem);  // Langsung work!                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PATTERN dengan closest():                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Berguna jika target bisa nested elemen                      │   │
│  │  container.addEventListener('click', (e) => {                    │   │
│  │    const card = e.target.closest('.card');                       │   │
│  │    if (!card) return;  // Klik bukan di card                    │   │
│  │                                                                  │   │
│  │    const cardId = card.dataset.id;                               │   │
│  │    console.log('Card clicked:', cardId);                         │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEUNTUNGAN DELEGATION:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Hemat memory (1 listener vs banyak)                        │   │
│  │  ✅ Elemen dinamis otomatis handled                            │   │
│  │  ✅ Lebih mudah di-maintain                                    │   │
│  │  ✅ Performa lebih baik                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Other Useful Events

```
EVENT LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WINDOW/DOCUMENT EVENTS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // DOM ready                                                   │   │
│  │  document.addEventListener('DOMContentLoaded', () => {           │   │
│  │    console.log('DOM fully loaded');                              │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // All resources loaded (images, etc)                          │   │
│  │  window.addEventListener('load', () => {                         │   │
│  │    console.log('Page fully loaded');                             │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Window resize                                               │   │
│  │  window.addEventListener('resize', () => {                       │   │
│  │    console.log(window.innerWidth, window.innerHeight);           │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Scroll                                                      │   │
│  │  window.addEventListener('scroll', () => {                       │   │
│  │    console.log(window.scrollY);                                  │   │
│  │  });                                                            │   │
│  │                                                                  │   │
│  │  // Before leaving page                                         │   │
│  │  window.addEventListener('beforeunload', (e) => {                │   │
│  │    e.preventDefault();                                           │   │
│  │    return e.returnValue = '';  // Show confirmation             │   │
│  │  });                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOUCH EVENTS (Mobile):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  element.addEventListener('touchstart', handleTouch);            │   │
│  │  element.addEventListener('touchmove', handleTouch);             │   │
│  │  element.addEventListener('touchend', handleTouch);              │   │
│  │  element.addEventListener('touchcancel', handleTouch);           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DRAG & DROP:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  draggable.addEventListener('dragstart', handleDragStart);       │   │
│  │  draggable.addEventListener('dragend', handleDragEnd);           │   │
│  │  dropzone.addEventListener('dragover', handleDragOver);          │   │
│  │  dropzone.addEventListener('drop', handleDrop);                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEBOUNCE (untuk scroll/resize):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  function debounce(fn, delay) {                                  │   │
│  │    let timeoutId;                                                │   │
│  │    return function(...args) {                                    │   │
│  │      clearTimeout(timeoutId);                                    │   │
│  │      timeoutId = setTimeout(() => fn.apply(this, args), delay);  │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  window.addEventListener('scroll', debounce(() => {              │   │
│  │    console.log('Scrolled!');                                     │   │
│  │  }, 200));                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 9

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EVENT LISTENER:                                                       │
│  • Gunakan addEventListener() ⭐                                       │
│  • Bisa multiple handlers, bisa di-remove                             │
│                                                                         │
│  EVENT OBJECT:                                                         │
│  • e.target: elemen yang trigger event                                │
│  • e.currentTarget: elemen yang punya listener                        │
│  • e.preventDefault(): mencegah default behavior                      │
│  • e.stopPropagation(): menghentikan bubbling                         │
│                                                                         │
│  COMMON EVENTS:                                                        │
│  • Mouse: click, dblclick, mouseenter, mouseleave, mousemove         │
│  • Keyboard: keydown, keyup (e.key, e.code)                          │
│  • Form: submit, input, change, focus, blur                          │
│                                                                         │
│  EVENT PROPAGATION:                                                    │
│  • Capturing (down) → Target → Bubbling (up)                          │
│  • Default: bubbling phase                                            │
│                                                                         │
│  EVENT DELEGATION:                                                     │
│  • Pasang listener di parent, tangani children                        │
│  • Lebih efisien, handle dynamic elements                             │
│  • Gunakan e.target.closest() untuk targeting                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Form Validation
Buat form dengan validasi real-time (saat mengetik).

### Latihan 2: Keyboard Navigation
Buat image gallery yang bisa navigasi dengan arrow keys.

### Latihan 3: Todo List dengan Delegation
Buat todo list dengan add, complete, delete menggunakan event delegation.

---

## 12. Referensi

1. MDN Web Docs. "Introduction to Events."
2. JavaScript.info. "Events."
3. W3Schools. "JavaScript Events."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Web Project**
- Membuat proyek web lengkap
- Integrasi HTML, CSS, dan JavaScript
- Best practices dan tips deployment
