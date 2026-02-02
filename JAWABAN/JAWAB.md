sessionTest: [hilang/ada?] hilang tidak ada 
persistentTest: [hilang/ada?] ada tidak hilang

| **Halaman**                  | **cookieRoot** | **cookieAdmin** |
| `/index.html`                |  ada           | tidak ada       |
| `/admin/index.html`          |  ada           | ada             |
| `/admin/dashboard/index.html`|  ada           | ada             |


Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓ atau ✗? ✓
- /admin/dashboard ✓ atau ✗? ✓
- /profile ✓ atau ✗? ✗
- / ✓ atau ✗? ✗


Cookie Secure tersimpan di localhost HTTP? Ya 
Mengapa bisa tersimpan?   _Karna masih di local host_

1. Mengapa session cookie (tanpa Max-Age) berguna untuk login? untuk menjaga keamanan cookie agar tidak dipakai orang lain

2. Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan 
untuk cookie session ID? Jelaskan alasannya. nama untuk mengetahui siapa yang request dalam pembelian dan no telp untuk mengetahui pembeli gar mudah dihubungi

3. **Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly? orang akan bisa memainkan cookie kita untuk kejahatan


4. Kapan sebaiknya menggunakan Expires vs Max-Age?
max-ages jika kita ingin cookie tidak mudah hilang dan akan dipakai terus
expires digunakan ketika kita hanya ingin menggunakan cookie hanya sekali 

5. Apa yang terjadi jika Domain cookie di-set ke `.example.com`?

DELIVERABLE

1. [alt text](image.png)

2. a. ![alt text](image-1.png)
   b. ![alt text](image-2.png)
   c. ![alt text](image-3.png)
