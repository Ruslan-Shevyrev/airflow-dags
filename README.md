# Airflow DAGs

Сборник DAG-ов Apache Airflow для задач администрирования Oracle и загрузки справочника параметров Linux.

## DAG-и

| DAG | Назначение | Расписание | Oracle Connection ID |
| --- | --- | --- | --- |
| [`empty_subpartitions_tables`](dags/empty_subpartitions_tables.py) | Ставит в очередь задания на поиск пустых сегментов таблиц Oracle. | Первого числа каждого месяца в 00:00 (`0 0 1 * *`) | `apex_ms_es_consumer` |
| [`tables_with_inserts_only`](dags/tables_with_inserts_only.py) | Ставит в очередь задания на поиск таблиц, в которые данные только добавляются. | По вторникам в 01:00 (`00 01 * * 2`) | `apex_ms_tables_insert_consumer` |
| [`load_linux_core_parameters_info`](dags/load_linux_core_parameters_info.py) | Загружает описания параметров Linux sysctl с `kernel.org` и обновляет справочник в Oracle через `MERGE`. | Ручной запуск | `apex` |

Время запуска указано в часовом поясе DAG-а. Код использует даты без явного часового пояса, поэтому он определяется конфигурацией Airflow. Пропущенные запуски по расписанию автоматически не восполняются (`catchup=False`).

## Структура репозитория

| Путь | Содержимое |
| --- | --- |
| [`dags/`](dags/) | DAG-и для развёртывания в Airflow. |
| [`sql/`](sql/) | SQL и PL/SQL, сгруппированные по проектам. Имя файла соответствует коду скрипта в Oracle. |
| [`sql/load_linux_core_parameters_info/samples/`](sql/load_linux_core_parameters_info/samples/) | Образцы документации sysctl. При запуске DAG скачивает документацию с `kernel.org`. |
| [`archive/`](archive/) | Предыдущая реализация `empty_subpartitions_tables`. |

<table>
	<tr>
		<td valign="center" width="49%"><img src="https://github.com/Ruslan-Shevyrev/Ruslan-Shevyrev/blob/main/logoRS/logo_mini.gif" title="logo"></td>
		<td valign="center" width="49%"><img src="https://github.com/Ruslan-Shevyrev/Ruslan-Shevyrev/blob/main/logoRS/logoRS_FULL.png" title="RuslanShevyrev"></td>
	</tr>
</table>