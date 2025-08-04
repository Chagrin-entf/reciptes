<template>
  <footer class="app-footer">
    <div class="footer-content">
      <div class="footer-section">
        <h3 class="footer-title">Рецепты-бабушки</h3>
        <p class="footer-text">Домашние рецепты для всей семьи</p>
      </div>

      <div class="footer-section">
        <h4 class="footer-subtitle">Разделы</h4>
        <ul class="footer-links">
          <li><router-link to="/">Главная</router-link></li>
          <li><router-link to="/recipes">Все рецепты</router-link></li>
          <li><router-link to="/categories">Категории</router-link></li>
          <li><router-link to="/about">О проекте</router-link></li>
        </ul>
      </div>

      <div class="footer-section">
        <h4 class="footer-subtitle">Контакты</h4>
        <ul class="footer-contacts">
          <li>
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M4 4H20C21.1 4 22 4.9 22 6V18C22 19.1 21.1 20 20 20H4C2.9 20 2 19.1 2 18V6C2 4.9 2.9 4 4 4Z" stroke="currentColor" stroke-width="2"/>
              <path d="M22 6L12 13L2 6" stroke="currentColor" stroke-width="2"/>
            </svg>
            recipes@babushka.com
          </li>
          <li>
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M22 16.92V19.92C22 20.47 21.55 20.92 21 20.92H19C18.45 20.92 18 20.47 18 19.92V16.92C18 16.37 18.45 15.92 19 15.92H21C21.55 15.92 22 16.37 22 16.92Z" stroke="currentColor" stroke-width="2"/>
              <path d="M19 12.92H21C21.55 12.92 22 13.37 22 13.92V16.92C22 17.47 21.55 17.92 21 17.92H19C18.45 17.92 18 17.47 18 16.92V13.92C18 13.37 18.45 12.92 19 12.92Z" stroke="currentColor" stroke-width="2"/>
              <path d="M10 3H14C16.76 3 19 5.24 19 8V8.5C19 9.05 18.55 9.5 18 9.5H6C5.45 9.5 5 9.05 5 8.5V8C5 5.24 7.24 3 10 3Z" stroke="currentColor" stroke-width="2"/>
              <path d="M5 9.5V18C5 19.1 5.9 20 7 20H17C18.1 20 19 19.1 19 18V9.5" stroke="currentColor" stroke-width="2"/>
            </svg>
            +7 (123) 456-78-90
          </li>
        </ul>
      </div>

      <div class="footer-section">
        <h4 class="footer-subtitle">Соцсети</h4>
        <div class="footer-social">
          <a href="#" aria-label="Facebook">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M18 2H15C13.6739 2 12.4021 2.52678 11.4645 3.46447C10.5268 4.40215 10 5.67392 10 7V10H7V14H10V22H14V14H17L18 10H14V7C14 6.73478 14.1054 6.48043 14.2929 6.29289C14.4804 6.10536 14.7348 6 15 6H18V2Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </a>
          <a href="#" aria-label="Instagram">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <rect x="2" y="2" width="20" height="20" rx="5" ry="5" stroke="currentColor" stroke-width="2"/>
              <path d="M16 11.37C16.1234 12.2022 15.9813 13.0522 15.5938 13.799C15.2063 14.5458 14.5931 15.1514 13.8416 15.5297C13.0901 15.9079 12.2384 16.0396 11.4078 15.9059C10.5772 15.7723 9.80976 15.3801 9.21484 14.7852C8.61992 14.1902 8.22773 13.4228 8.09406 12.5922C7.96039 11.7616 8.09206 10.9099 8.47032 10.1584C8.84858 9.40685 9.45418 8.79374 10.201 8.40624C10.9478 8.01874 11.7978 7.87658 12.63 8C13.4789 8.12588 14.2648 8.52146 14.8717 9.1283C15.4785 9.73515 15.8741 10.5211 16 11.37Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M17.5 6.5H17.51" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </a>
          <a href="#" aria-label="VK">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M14 9H16C16 7.4087 15.3679 5.88258 14.2426 4.75736C13.1174 3.63214 11.5913 3 10 3C8.4087 3 6.88258 3.63214 5.75736 4.75736C4.63214 5.88258 4 7.4087 4 9H6C6 8.20435 6.31607 7.44129 6.87868 6.87868C7.44129 6.31607 8.20435 6 9 6C9.79565 6 10.5587 6.31607 11.1213 6.87868C11.6839 7.44129 12 8.20435 12 9V15C12 15.7956 11.6839 16.5587 11.1213 17.1213C10.5587 17.6839 9.79565 18 9 18H4V21H9C10.5913 21 12.1174 20.3679 13.2426 19.2426C14.3679 18.1174 15 16.5913 15 15V9Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M18 7V16H21V7H18Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M18 7V5C18 4.20435 17.6839 3.44129 17.1213 2.87868C16.5587 2.31607 15.7956 2 15 2H14" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </a>
        </div>
      </div>
    </div>

    <div class="footer-bottom">
      <p>© 2023 Рецепты-бабушки. Все права защищены.</p>
    </div>
  </footer>
</template>

<style scoped>
.app-footer {
    background-color: #f9f9f9;
    color: #333;
    padding: 40px 0 0;
    border-top: 1px solid #e0e0e0;
}

.footer-content {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 20px;
}

.footer-section {
    margin-bottom: 30px;
}

.footer-title {
    color: #4CAF50;
    font-size: 1.5rem;
    margin-bottom: 15px;
}

.footer-text {
    color: #666;
    line-height: 1.6;
}

.footer-subtitle {
    font-size: 1.1rem;
    margin-bottom: 15px;
    color: #444;
}

.footer-links li,
.footer-contacts li {
    margin-bottom: 10px;
    display: flex;
    align-items: center;
}

.footer-links a,
.footer-contacts li {
    color: #666;
    transition: color 0.2s;
    text-decoration: none;
}

.footer-links a:hover {
    color: #4CAF50;
}

.footer-contacts svg {
    margin-right: 10px;
    color: #4CAF50;
}

.footer-social {
    display: flex;
    gap: 15px;
}

.footer-social a {
    color: #666;
    transition: color 0.2s;
}

.footer-social a:hover {
    color: #4CAF50;
}

.footer-social svg {
    width: 24px;
    height: 24px;
}

.footer-bottom {
    background-color: #e9e9e9;
    padding: 15px 0;
    text-align: center;
    color: #666;
    font-size: 0.9rem;
}

@media (max-width: 768px) {
.footer-content {
    grid-template-columns: 1fr;
    gap: 20px;
}

.footer-section {
    margin-bottom: 20px;
}
}
</style>