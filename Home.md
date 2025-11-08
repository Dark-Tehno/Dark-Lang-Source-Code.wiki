<!DOCTYPE html>
<html lang="ru"><head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="author" content="vsp210 with Dark.Tehno">
    <meta name="description" content="Dark-Lang - Язык программирования Dark">
    <title>Документация по языку Dark</title>
    <link rel="stylesheet" href="https://vsp210.ru/static/css/main.css">
    <link rel="stylesheet" href="https://vsp210.ru/static/css/portfolio/darklang.css">
    <style>
        body.sidebar-collapsed #content {
            margin-left: 0;
        }
    </style>
</head>
<body>

<button id="sidebar-toggle" title="Скрыть навигацию">«</button>

<nav id="sidebar">
    <h2>Навигация</h2>
    <ul>
        <li><a href="#intro">Введение</a></li>
        <li><a href="#syntax">Синтаксис</a>
            <ul>
                <li><a href="#syntax-vars">Переменные</a></li>
                <li><a href="#syntax-types">Типы данных</a></li>
                <li><a href="#syntax-operators">Операторы</a></li>
                <li><a href="#syntax-control">Управляющие конструкции</a></li>
                <li><a href="#syntax-functions">Функции</a></li>
                <li><a href="#syntax-try-except">Обработка ошибок</a></li>
                <li><a href="#syntax-import">Импорт модулей</a></li>
                <li><a href="#syntax-comments">Комментарии</a></li>
                <li><a href="#syntax-directives">Директивы</a></li>
            </ul>
        </li>
        <li><a href="#oop">ООП: Классы и Объекты</a>
            <ul>
                <li><a href="#oop-defining">Определение классов</a></li>
                <li><a href="#oop-constructor">Конструктор</a></li>
                <li><a href="#oop-instances">Создание объектов</a></li>
                <li><a href="#oop-inheritance">Наследование</a></li>
                <li><a href="#oop-special-methods">Специальные методы</a></li>
                <li><a href="#oop-private">Приватные члены</a></li>
            </ul>
        </li>
        <li><a href="#builtins">Встроенные функции</a></li>
        <li><a href="#stdlib">Стандартная библиотека</a>
            <ul>
                <li><a href="#module-vsp210">Модуль vsp210(От создателя)</a></li>
                <li><a href="#module-http">Модуль http</a></li>
                <li><a href="#module-math">Модуль math</a></li>
                <li><a href="#module-os">Модуль os</a></li>
                <li><a href="#module-stdlib-lib">Модуль stdlib</a></li>
                <li><a href="#module-time">Модуль time</a></li>
                <li><a href="#module-file">Модуль file</a></li>
                <li><a href="#module-gui">Модуль gui</a></li>
                <li><a href="#module-color">Модуль color</a></li>
            </ul>
        </li>
        <li><a href="#extensions">Python-расширения</a></li>
        <li><a href="#dpm">Менеджер пакетов (dpm)</a>
            <ul>
                <li><a href="#dpm-usage">Использование</a></li>
                <li><a href="#dpm-requirements">Файл зависимостей</a></li>
                <li><a href="#dpm-publishing">Создание пакета</a></li>
            </ul>
        </li>
    </ul>
</nav>

<main id="content">
    <section id="intro">
        <img src="https://vsp210.ru/static/img/image-not_bg.png" alt="Логотип Dark" class="intro-logo">
        <h1>Язык программирования Dark</h1>
        <p>Добро пожаловать в официальную документацию по языку программирования <strong>Dark</strong>.</p>
        <p>Dark — это современный, динамический язык программирования, созданный для простоты и эффективности. Его синтаксис интуитивно понятен, что делает его отличным выбором как для начинающих, так и для опытных разработчиков. Эта документация поможет вам изучить основы языка, его синтаксис и стандартную библиотеку, чтобы вы могли начать создавать свои собственные программы.</p>
        <p>Для удобной разработки на языке Dark рекомендуется использовать официальное <a href="https://marketplace.visualstudio.com/items?itemName=vsp210.dark-lang" target="_blank">расширение для Visual Studio Code</a>, которое предоставляет подсветку синтаксиса, автодополнение и другие полезные функции.</p>
        <a href="https://vsp210.ru/media/static_files_uploads/Dark-Lang-setup-v0.3.7-p1.exe">Скачать установщик Dark-0.3.7-p1</a>
        <br><br>
        <a href="https://github.com/Dark-Tehno/Dark-Lang-Source-Code/">Исходный код</a>
    </section>
</main>