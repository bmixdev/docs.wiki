
Основные шаги:
Запрос логина и пароля (через консоль).
Режим работы: Экспорт или импорт.
Запрос к Zabbix API для получения токена авторизации.
Экспорт/Импорт данных с фильтрацией по метке и значению.

```
import java.io.*;
import java.net.URI;
import java.net.http.*;
import java.net.http.HttpRequest.*;
import java.nio.file.*;
import java.util.*;
import org.json.JSONArray;
import org.json.JSONObject;

public class ZabbixExportImport {

    // URL Zabbix API
    private static final String ZABBIX_URL = "http://zabbix-server/api_jsonrpc.php";
    
    // Переменные для фильтрации
    private static String tagKey = "environment";
    private static String tagValue = "production";

    // Функция для выполнения запросов к Zabbix API
    public static JSONObject invokeZabbixRequest(String method, JSONObject params, String authToken) throws Exception {
        // Подготовка запроса
        JSONObject body = new JSONObject();
        body.put("jsonrpc", "2.0");
        body.put("method", method);
        body.put("params", params);
        body.put("id", 1);
        
        if (authToken != null) {
            body.put("auth", authToken);
        }

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(ZABBIX_URL))
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(body.toString()))
            .build();
        
        // Выполнение запроса
        HttpClient client = HttpClient.newHttpClient();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());

        // Обработка ответа
        JSONObject responseJson = new JSONObject(response.body());
        if (responseJson.has("error")) {
            throw new Exception("Error: " + responseJson.getJSONObject("error").getString("message"));
        }

        return responseJson.getJSONObject("result");
    }

    // Получение токена авторизации
    public static String getAuthToken(String username, String password) throws Exception {
        JSONObject params = new JSONObject();
        params.put("user", username);
        params.put("password", password);
        
        JSONObject result = invokeZabbixRequest("user.login", params, null);
        return result.getString("auth");
    }

    // Экспорт данных из Zabbix
    public static void exportData(String authToken, String filePath) throws Exception {
        JSONObject params = new JSONObject();
        params.put("output", "extend");
        params.put("selectTags", "extend");
        
        // Фильтрация по метке
        JSONArray tags = new JSONArray();
        JSONObject tagFilter = new JSONObject();
        tagFilter.put("tag", tagKey);
        tagFilter.put("value", tagValue);
        tags.put(tagFilter);
        params.put("filter", new JSONObject().put("tags", tags));

        // Запрос данных
        JSONArray items = invokeZabbixRequest("item.get", params, authToken).getJSONArray("items");

        // Сохранение в файл
        Files.write(Paths.get(filePath), items.toString(4).getBytes());
        System.out.println("Данные успешно сохранены в " + filePath);
    }

    // Импорт данных в Zabbix
    public static void importData(String authToken, String filePath) throws Exception {
        String content = new String(Files.readAllBytes(Paths.get(filePath)));
        JSONArray items = new JSONArray(content);

        for (int i = 0; i < items.length(); i++) {
            JSONObject item = items.getJSONObject(i);
            JSONObject params = new JSONObject();
            params.put("hostid", item.getString("hostid"));
            params.put("name", item.getString("name"));
            params.put("key_", item.getString("key_"));
            params.put("type", item.getInt("type"));
            params.put("value_type", item.getInt("value_type"));
            params.put("delay", item.getString("delay"));
            
            // Создание элемента в Zabbix
            invokeZabbixRequest("item.create", params, authToken);
            System.out.println("Элемент создан: " + item.getString("name"));
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Запрос логина и пароля
        System.out.print("Введите логин Zabbix: ");
        String username = scanner.nextLine();
        System.out.print("Введите пароль Zabbix: ");
        String password = scanner.nextLine();
        
        try {
            // Получаем токен авторизации
            String authToken = getAuthToken(username, password);
            System.out.println("Успешный вход! Токен получен.");

            // Выбор режима работы
            System.out.print("Выберите режим (export/import): ");
            String mode = scanner.nextLine();

            // Запрос файла
            System.out.print("Введите путь к файлу: ");
            String filePath = scanner.nextLine();

            if ("export".equalsIgnoreCase(mode)) {
                exportData(authToken, filePath);
            } else if ("import".equalsIgnoreCase(mode)) {
                importData(authToken, filePath);
            } else {
                System.out.println("Неверный режим. Используйте 'export' или 'import'.");
            }

        } catch (Exception e) {
            System.out.println("Ошибка: " + e.getMessage());
        } finally {
            scanner.close();
        }
    }
}
```

Объяснение кода:
Импорт библиотек:
Используем стандартные библиотеки Java для работы с HTTP-запросами (HttpClient), файловой системой (Files), и JSON-данными (JSONObject и JSONArray из библиотеки org.json).

Метод invokeZabbixRequest:
Этот метод отправляет HTTP-запрос в Zabbix API с использованием библиотеки HttpClient. Он принимает метод API, параметры запроса и (по желанию) токен авторизации.

Метод getAuthToken:
Получает токен авторизации, отправляя запрос с логином и паролем. Токен затем используется для дальнейших операций.

Методы для экспорта и импорта:

exportData: Получает элементы из Zabbix, фильтруя их по метке, и сохраняет данные в JSON-файл.
importData: Загружает элементы из JSON-файла и создает их в Zabbix.
Консольный ввод/вывод:
Весь ввод (логин, пароль, режим, путь к файлу) осуществляется через консоль, а результаты работы выводятся в консоль.

2. Зависимости
Для работы с JSON используем библиотеку org.json. Если у вас её нет, скачайте и добавьте её в проект. Можно подключить её через Maven или Gradle, или просто добавить JAR-файл в проект.

Maven зависимость:

xml
Копировать
Редактировать
<dependency>
    <groupId>org.json</groupId>
    <artifactId>json</artifactId>
    <version>20210307</version>
</dependency>
3. Как запустить
Компилируйте и запускайте приложение.
Вводите логин и пароль для Zabbix.
Выбирайте режим работы (export/import) и путь к файлу.
Для экспорта приложение создаст JSON файл с элементами данных, а для импорта — создаст элементы данных в Zabbix.
Примечания:
Для корректной работы с Zabbix API и успешного импорта/экспорта убедитесь, что у вас есть нужные права доступа на сервере Zabbix.
Также, обязательно настройте tagKey и tagValue, если хотите изменить фильтрацию.