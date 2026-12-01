# Источники к первому чекпойнту ВКР

## Персонализация времени похода

- Prisner E., Sui P. **Tailor-Made Linear Hiking-Time Formulas.** Препринт, 2022. Авторы подбирают индивидуальные формулы по прошлым походам четырёх туристов и обсуждают единый множитель темпа. Это ближайший аналог. В нашей проверке фиксируем короткую историю в 1, 3 и 5 походов и сравниваем общую и раздельные поправки на одних и тех же будущих маршрутах 134 аккаунтов. [Prisner и Sui, препринт 2022 года](https://www.researchgate.net/publication/358947864_Tailor-Made_Linear_Hiking-Time_Formulas).

- Asako M., Tahara Y., Ohsuga A., Sei Y. **Deep Learning-Based Travel Time Estimation in Hiking with Consideration of Individual Walking Ability.** Cybernetics and Information Technologies, 24(4), 3–21, 2024. Источник модели HikingTTE и подготовленных треков. В эксперименте авторы оценивают способность туриста по уже пройденной части текущего маршрута и прогнозируют оставшееся время. Прогноз до старта по прошлым походам предложен в статье как дальнейшая работа (раздел 6). [Текст статьи](https://cit.iict.bas.bg/CIT-2024/v-24-4/10341-Volume24_Issue_4-01_paper.pdf). [DOI 10.2478/cait-2024-0033](https://doi.org/10.2478/cait-2024-0033).

## Рельеф и базовый прогноз

- Tobler W. **Three Presentations on Geographical Analysis and Modeling.** Technical Report 93-1. NCGIA, 1993. В первой части отчёта приведена зависимость скорости ходьбы от уклона в направлении движения. По этой формуле мы получаем начальную оценку времени каждого участка. [Оригинальный отчёт](https://escholarship.org/content/qt05r820mz/qt05r820mz_noSplash_8f1f13a718ba4a0db0079773ffa4a7af.pdf).

- Wood A., Mackaness W., Simpson T. I., Armstrong J. D. **Improved prediction of hiking speeds using a data driven approach.** PLOS ONE, 18(12), e0295848, 2023. Ближайший аналог эксперимента с рельефом. Авторы отдельно учитывают уклон вдоль пути и крутизну окружающего склона при оценке скорости ходьбы. В ВКР проверяем, уменьшает ли такая информация ошибку в минутах для целого похода в другом районе. [Текст и DOI 10.1371/journal.pone.0295848](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0295848).

- Márquez-Pérez J., Vallejo-Villalta I., Álvarez-Francoso J. I. **Estimated travel time for walking trails in natural areas.** Geografisk Tidsskrift–Danish Journal of Geography, 117(1), 53–62, 2017. Авторы сравнивают расчётное и фактическое время на пешеходных маршрутах и предлагают модификацию функции Тоблера. Работа даёт пример того, как проверить поправку к базовому прогнозу. [DOI 10.1080/00167223.2017.1316212](https://doi.org/10.1080/00167223.2017.1316212).

## Методика проверки

- Roberts D. R. et al. **Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure.** Ecography, 40, 913–929, 2017. Авторы объясняют, когда близкие места или даты в обучающей и тестовой выборках завышают оценку точности. Это обоснование для проверки в отложенном районе и во времени. Конкретное правило отбора прошлых походов мы задаём в эксперименте. [Текст статьи](https://www.biom.uni-freiburg.de/mitarbeiter/dormann/roberts-et-al-2017-ecography.pdf/at_download/file). [DOI 10.1111/ecog.02881](https://doi.org/10.1111/ecog.02881).

## Данные и код

- GPS recorded hikes from hikr.org — исходный архив походов, использованный для проверки связи записей с аккаунтами. [Kaggle](https://www.kaggle.com/datasets/roccoli/gpx-hike-tracks)
- HikingTTE — код модели и подготовленные GPS-треки для экспериментов с прогнозом времени. [Репозиторий авторов](https://github.com/tarutaru2048/HikingTTE)
- swissALTI3D — цифровая модель рельефа Швейцарии для оценки крутизны склона вокруг тропы. [Федеральное управление топографии swisstopo](https://www.swisstopo.admin.ch/en/height-model-swissalti3d)
