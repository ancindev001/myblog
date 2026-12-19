
---
title: 'Punya blog lagi'
description: 'kenapa astro blog'
pubDate: 'Dec 19 2026'
---


Setelah sekian lama aku tidak aktif membuat artikel di blog kali ini aku menyempatkan buat bikin blog lagi, saat itu aku masih bingung mau platform apa yang akan dipakai. sebelumnya aku biasa menulis artikel blog di platform yang sudah siap pakai seperti blooger atau wordpress.com, tapi akhir akhir ini menulis blog disana terkesan seperti membosankan, apalagi karna banyaknya batasan batasan yang membuat kita sulit untuk mengkostumisasinya, mulai dari tema, layout dan sebagainya. oleh karena itu tidak ada keinginan untuk melanjutkannya.

makin kesini aku baru tahu ternyata menulis blog tidak hanya lewat platform blogging kayak blogger atau wordpress saja, melainkan bisa dengan menghosting blog di platform seperti Github pages. Github sendiri merupakan situs untuk menghosting kode program secara online dengan git, tapi juga menyediakan fitur Github pages untuk mendeploy halaman statis, misal untuk dokumentasi kode yang dibuat oleh developer tersebut. nah selain itu kita bisa menggunakan nya sebagai platform untuk ngeblog juga, karena blog itu sendiri cuma tulisan saja sebenarnya bisa di buat tanpa backend database yang ribet, cukup file statis aja dan bisa langsung di publikasikan.

### Static site generator

setelah aku cari informasinya ternyata ada tools yanng bernama ssg atau static site generator, buat apa? kalau dilihat dari namanya sudah agak ketebak bahwa tools buat generate situs statis, situs statis ini memang aku cukup familier karna ya memang tanpa database. 

ternyata ada banyak tools untuk membuat static site itu seperti jekyll, hugo. dan memang itu yang populer karna banyak tutorial yang menyarankan itu. dan ya termasuk astro yang aku pakai ini, ternyata bisa dibuat ssg seperti itu. aku fikir astro ini dulunya sama kayak framework react/vue tapi setelah menelusuri lebih lagi ternyata astro ini adalah framework untuk membuat website seperti blog, landing pages dan dokumentasi.

salah satu fitur yang menarik adalah konsep astro island, yang merender komponen ke static HTML dan memuat Javascript hanya untuk komponen tertentu saja. juga dia tidak bergantung pada ui framework apapun, kita bisa bebas memilih entah itu mau React, Vue, Svelte pokoknya apa saja sesuai kenyamanan kita mau buat apa.

**SSG** adalah mode defaultnya, kita juga bisa supaya menggunakan **SSR** atau server-side rendering jadi komponen dirender di server ya bisa akses ke database atau api tentunya dan ya cukup banyak juga platform yang menyediakannya termasuk Clouflare, vercel, netlify atau kita pasang di VPS dengan nodejs.

### Markdown
Markdown adalah syntax khusus untuk mengatur format teks pakai karakter sederhana dan disimpan dalam file dengan format md. 
misal kalau aku mau buat tulisan jadi **tebal** kita bisa pakai `**tebal**` seperti itu, *miring* ditulis pakai ini `*miring*` dan seterusnya, kamu bias baca lebih lanjut di [halaman wikipedia](https://id.wikipedia.org/wiki/Markdown).

nah jadi dengan static site ini aku bisa nulis pakai Markdown ini jadi lebih mudah dan enak dipakai tanpa harus pakai kode HTML yang buat jadi agak ribet, kecuali memang kaalau butuh tag yang kompleks baru pakai HTML :)
