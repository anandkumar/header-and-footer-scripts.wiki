jQuery(document).ready(function($) {
    // Проверяем, что это мобильное устройство (ширина экрана)
    if ($(window).width() <= 768) {
        var descriptionTabTitle = $('#tab-title-description');
        var descriptionPanel = $('.woocommerce-Tabs-panel--description');

        // Изначально скрываем панель описания, чтобы избежать "мелькания"
        descriptionPanel.removeClass('is-open').css({'max-height': '0', 'padding-top': '0', 'padding-bottom': '0', 'opacity': '0', 'visibility': 'hidden'});
        descriptionTabTitle.removeClass('active');

        // Обработчик клика по заголовку "Описание"
        descriptionTabTitle.on('click', function(e) {
            e.preventDefault(); // Предотвращаем переход по ссылке
            e.stopPropagation(); // Предотвращаем всплытие события, если есть другие обработчики

            // Переключаем класс 'active' для заголовка
            $(this).toggleClass('active');

            // Переключаем класс 'is-open' для панели описания
            descriptionPanel.toggleClass('is-open');

            // Дополнительная логика для анимации, если необходимо (уже есть в CSS)
        });
    }
});