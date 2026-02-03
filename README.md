<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026 사각사각 - Paper Journal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    
    <!-- Firebase SDK 임포트 -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.0.1/firebase-app.js";
        import { getFirestore, collection, doc, setDoc, deleteDoc, onSnapshot, query, orderBy, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.0.1/firebase-firestore.js";
        import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.0.1/firebase-auth.js";

        const firebaseConfig = {
            apiKey: "AIzaSyCOsXpkXLXwJMvgYRXJgSI32rNLd8dgLK0",
            authDomain: "bokk-55eae.firebaseapp.com",
            projectId: "bokk-55eae",
            storageBucket: "bokk-55eae.firebasestorage.app",
            messagingSenderId: "757990079253",
            appId: "1:757990079253:web:bf6797ebd2945aaf6bc71c",
            measurementId: "G-4DDTSP9ZM7"
        };

        let db, auth;

        try {
            const app = initializeApp(firebaseConfig);
            db = getFirestore(app);
            auth = getAuth(app);

            window.db = db;
            window.auth = auth;

            signInAnonymously(auth).catch((error) => {
                console.error("로그인 실패:", error);
            });

            onAuthStateChanged(auth, (user) => {
                if (user) {
                    window.currentUser = user;
                    startListening();
                }
            });
        } catch (e) {
            console.error("Firebase 초기화 에러:", e);
        }

        function startListening() {
            if (!window.currentUser || !db) return;

            const q = query(
                collection(db, "users", window.currentUser.uid, "journals"),
                orderBy("createdAt", "desc")
            );

            onSnapshot(q, (snapshot) => {
                const books = [];
                snapshot.forEach((doc) => {
                    books.push({ id: doc.id, ...doc.data() });
                });
                window.updateBooksFromServer(books);
            }, (error) => {
                console.error("데이터 읽기 오류:", error);
            });
        }

        window.saveBookToServer = async (book) => {
            if (!window.currentUser || !db) return;
            try {
                const bookRef = doc(db, "users", window.currentUser.uid, "journals", String(book.id));
                await setDoc(bookRef, {
                    ...book,
                    updatedAt: serverTimestamp(),
                    createdAt: book.createdAt || serverTimestamp()
                }, { merge: true });
            } catch (e) {
                console.error("저장 오류:", e);
            }
        };

        window.deleteBookFromServer = async (id) => {
            if (!window.currentUser || !db) return;
            try {
                await deleteDoc(doc(db, "users", window.currentUser.uid, "journals", String(id)));
            } catch (e) {
                console.error("삭제 오류:", e);
            }
        };
    </script>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Gamja+Flower&family=Noto+Serif+KR:wght@300;400;700&display=swap');
        
        :root {
            --paper-color: #fcfcfc;
            --line-color: #f0f0f0;
            --deep-pink: #ff8fa3;
            --star-yellow: #f1c40f;
            --text-main: #2d3436;
        }

        body {
            font-family: 'Noto Serif KR', serif;
            background-color: #f4f4f4;
            color: var(--text-main);
            margin: 0;
            display: flex;
            justify-content: center;
            min-height: 100vh;
        }

        .notebook {
            width: 95%;
            max-width: 1200px;
            min-height: 100vh;
            background-color: var(--paper-color);
            background-image: linear-gradient(var(--line-color) 1px, transparent 1px);
            background-size: 100% 3rem;
            box-shadow: 0 0 30px rgba(0,0,0,0.08);
            position: relative;
            padding-bottom: 100px;
            margin: 0 auto;
        }

        .gamja-flower {
            font-family: 'Gamja Flower', cursive;
        }

        header {
            padding: 5rem 0 3rem;
            text-align: center;
        }

        header h1 {
            font-family: 'Gamja Flower', cursive;
            font-size: 3.5rem;
            opacity: 0.9;
            color: var(--text-main);
        }

        #book-list {
            padding: 0 5%;
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 2rem;
            min-height: 300px;
            align-content: start;
        }

        .book-tab {
            background: white;
            border: 1px solid #eee;
            border-radius: 16px;
            padding: 1.5rem;
            display: flex;
            gap: 1.2rem;
            position: relative;
            transition: all 0.3s ease;
            box-shadow: 4px 4px 15px rgba(0,0,0,0.03);
        }

        .cover-slot {
            width: 90px;
            height: 125px;
            background-color: #fafafa;
            border: 1px solid #f0f0f0;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            overflow: hidden;
            flex-shrink: 0;
            border-radius: 8px;
        }

        .cover-slot img { width: 100%; height: 100%; object-fit: cover; }

        .star-rating i {
            font-size: 1rem;
            color: #f0f0f0;
            cursor: pointer;
            margin-right: 3px;
        }

        .star-rating i.active { color: var(--star-yellow); }

        .review-input {
            width: 100%;
            border: none;
            outline: none;
            background: transparent;
            resize: none;
            font-size: 1.4rem;
            color: #444;
            margin-top: 0.5rem;
            font-family: 'Gamja Flower', cursive;
            min-height: 80px;
            line-height: 1.4;
        }

        .fab {
            position: fixed;
            bottom: 4rem;
            right: 4rem; 
            width: 65px;
            height: 65px;
            background-color: var(--deep-pink);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 25px rgba(255, 143, 163, 0.4);
            cursor: pointer;
            z-index: 100;
            transition: transform 0.2s;
        }

        .fab:hover { transform: scale(1.1); }

        .delete-btn {
            position: absolute;
            top: 0.8rem;
            right: 1rem;
            color: #ddd;
            cursor: pointer;
            transition: color 0.2s;
        }

        .delete-btn:hover { color: var(--deep-pink); }

        /* 페이지네이션 스타일 */
        .pagination {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 1rem;
            margin-top: 4rem;
            margin-bottom: 2rem;
        }

        .page-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-family: 'Gamja Flower', cursive;
            font-size: 1.5rem;
            transition: all 0.2s;
            background: transparent;
            border: 1px solid transparent;
        }

        .page-btn.active {
            background-color: var(--deep-pink);
            color: white;
            box-shadow: 0 4px 10px rgba(255, 143, 163, 0.3);
        }

        .page-btn:hover:not(.active) {
            background-color: #fce4ec;
        }

        @media (max-width: 900px) {
            #book-list { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <div class="notebook">
        <header>
            <h1 id="main-title" class="gamja-flower">2026 사각사각-1</h1>
        </header>

        <main>
            <div id="book-list">
                <div class="col-span-full text-center py-40 opacity-20">
                    <p class="gamja-flower" style="font-size:1.5rem">서재 문을 열고 있어요...</p>
                </div>
            </div>

            <!-- 페이지네이션 컨테이너 -->
            <div id="pagination" class="pagination"></div>
        </main>
    </div>

    <div class="fab" onclick="addNewBookTab()">
        <i class="fas fa-plus text-2xl"></i>
    </div>

    <script>
        let allBooks = []; 
        let currentPage = 1;
        const itemsPerPage = 4; // 한 페이지에 4개씩 표시

        window.updateBooksFromServer = (books) => {
            allBooks = books;
            // 만약 현재 페이지에 데이터가 없는데 이전 페이지가 있다면 자동으로 이동
            const maxPage = Math.max(1, Math.ceil(allBooks.length / itemsPerPage));
            if (currentPage > maxPage) currentPage = maxPage;
            
            renderBooks();
            renderPagination();
            updateTitle();
        };

        function updateTitle() {
            document.getElementById('main-title').innerText = `2026 사각사각-${currentPage}`;
        }

        function changePage(page) {
            currentPage = page;
            renderBooks();
            renderPagination();
            updateTitle();
            // 페이지 이동 시 상단으로 부드럽게 스크롤
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function addNewBookTab() {
            const id = Date.now();
            const newBook = {
                id: id,
                cover: '',
                rating: 0,
                review: '',
                date: new Date().toLocaleDateString('ko-KR'),
                createdAt: new Date().getTime()
            };
            
            if(window.saveBookToServer) {
                window.saveBookToServer(newBook);
            }
        }

        function setRating(id, rating) {
            const book = allBooks.find(b => b.id == id);
            if (book) {
                book.rating = rating;
                window.saveBookToServer(book);
            }
        }

        function updateReview(id, text) {
            const book = allBooks.find(b => b.id == id);
            if (book && book.review !== text) {
                book.review = text;
                window.saveBookToServer(book);
            }
        }

        async function compressImage(base64Str, maxWidth = 800) {
            return new Promise((resolve) => {
                const img = new Image();
                img.src = base64Str;
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    let width = img.width;
                    let height = img.height;

                    if (width > maxWidth) {
                        height = (maxWidth / width) * height;
                        width = maxWidth;
                    }

                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    resolve(canvas.toDataURL('image/jpeg', 0.7));
                };
            });
        }

        async function handleImageUpload(id, event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = async (e) => {
                    const originalBase64 = e.target.result;
                    const compressedBase64 = await compressImage(originalBase64);
                    
                    const book = allBooks.find(b => b.id == id);
                    if (book) {
                        book.cover = compressedBase64;
                        window.saveBookToServer(book);
                    }
                };
                reader.readAsDataURL(file);
            }
        }

        function deleteTab(id) {
            if(!confirm('이 기록을 삭제할까요?')) return;
            if(window.deleteBookFromServer) {
                window.deleteBookFromServer(id);
            }
        }

        function renderBooks() {
            const list = document.getElementById('book-list');
            
            if (allBooks.length === 0) {
                list.innerHTML = `
                    <div class="col-span-full flex flex-col items-center justify-center py-40 opacity-20">
                        <i class="fas fa-feather-alt text-6xl mb-8"></i>
                        <p class="gamja-flower" style="font-size:2rem">첫 번째 기록을 기다리고 있어요</p>
                    </div>
                `;
                return;
            }

            // 현재 페이지에 해당하는 데이터만 추출
            const startIndex = (currentPage - 1) * itemsPerPage;
            const paginatedBooks = allBooks.slice(startIndex, startIndex + itemsPerPage);

            list.innerHTML = paginatedBooks.map(book => `
                <div class="book-tab" data-id="${book.id}">
                    <div class="delete-btn" onclick="deleteTab('${book.id}')"><i class="fas fa-trash-alt"></i></div>
                    
                    <div class="cover-slot" onclick="document.getElementById('file-${book.id}').click()">
                        ${book.cover ? 
                            `<img src="${book.cover}" alt="Book Cover">` : 
                            `<i class="fas fa-camera text-gray-200 text-xl"></i>`
                        }
                        <input type="file" id="file-${book.id}" class="hidden" accept="image/*" onchange="handleImageUpload('${book.id}', event)">
                    </div>

                    <div class="flex-grow w-full text-left">
                        <div class="flex justify-between items-center mb-1">
                            <div class="star-rating">
                                ${[1, 2, 3, 4, 5].map(num => `
                                    <i class="fas fa-star ${num <= book.rating ? 'active' : ''}" 
                                       onclick="setRating('${book.id}', ${num})"></i>
                                `).join('')}
                            </div>
                            <span class="gamja-flower text-gray-400" style="font-size:1rem">${book.date}</span>
                        </div>
                        
                        <textarea 
                            class="review-input" 
                            rows="3" 
                            placeholder="기록을 남겨주세요..."
                            onblur="updateReview('${book.id}', this.value)"
                        >${book.review || ''}</textarea>
                    </div>
                </div>
            `).join('');
        }

        function renderPagination() {
            const paginationContainer = document.getElementById('pagination');
            const totalPages = Math.ceil(allBooks.length / itemsPerPage);
            
            if (totalPages <= 1) {
                paginationContainer.innerHTML = '';
                return;
            }

            let paginationHtml = '';
            for (let i = 1; i <= totalPages; i++) {
                paginationHtml += `
                    <div class="page-btn ${i === currentPage ? 'active' : ''}" onclick="changePage(${i})">
                        ${i}
                    </div>
                `;
            }
            paginationContainer.innerHTML = paginationHtml;
        }
    </script>
</body>
</html>
