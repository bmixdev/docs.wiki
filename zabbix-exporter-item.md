```

# === Настройки Zabbix API ===
$ZabbixURL = "http://zabbix-server/api_jsonrpc.php"

# === Запрос логина и пароля у пользователя ===
$ZabbixUser = Read-Host "Введите логин Zabbix"
$ZabbixPassword = Read-Host "Введите пароль Zabbix" -AsSecureString
$ZabbixPassword = [System.Net.NetworkCredential]::new('', $ZabbixPassword).Password

# === Функция для выполнения запросов к Zabbix API ===
function Invoke-ZabbixRequest {
    param (
        [string]$Method,
        [hashtable]$Params,
        [string]$AuthToken = $null
    )

    $Body = @{
        jsonrpc = "2.0"
        method  = $Method
        params  = $Params
        id      = 1
    }

    if ($AuthToken) {
        $Body["auth"] = $AuthToken
    }

    $Response = Invoke-RestMethod -Uri $ZabbixURL -Method Post -Body ($Body | ConvertTo-Json -Depth 10) -ContentType "application/json"
    
    if ($Response.error) {
        Write-Host "Ошибка API: $($Response.error.message) - $($Response.error.data)" -ForegroundColor Red
        exit
    }
    
    return $Response.result
}

# === Получение токена авторизации ===
$AuthToken = Invoke-ZabbixRequest -Method "user.login" -Params @{
    user     = $ZabbixUser
    password = $ZabbixPassword
}

Write-Host "Успешный вход! Токен: $AuthToken" -ForegroundColor Green

# === Переменные для метки и значения ===
$tagKey = "environment"  # Имя метки
$tagValue = "production" # Значение метки

# === Функция для экспорта элементов данных ===
function Export-ZabbixItems {
    param (
        [string]$FilePath
    )

    # Получаем элементы данных с фильтрацией по метке
    $Items = Invoke-ZabbixRequest -Method "item.get" -Params @{
        output       = "extend"
        selectTags   = "extend"
        filter       = @{ "tags" = @([ordered]@{ "tag" = $tagKey; "value" = $tagValue }) }
    } -AuthToken $AuthToken

    # Сохранение в файл JSON
    $Items | ConvertTo-Json -Depth 10 | Out-File $FilePath
    Write-Host "Данные успешно сохранены в $FilePath" -ForegroundColor Cyan
}

# === Функция для импорта элементов данных в Zabbix ===
function Import-ZabbixItems {
    param (
        [string]$FilePath
    )

    # Читаем данные из JSON-файла
    $ItemsToImport = Get-Content -Path $FilePath | ConvertFrom-Json

    foreach ($item in $ItemsToImport) {
        $Params = @{
            hostid = $item.hostid
            name   = $item.name
            key_   = $item.key_
            type   = $item.type
            value_type = $item.value_type
            delay  = $item.delay
        }

        # Создаем элементы в Zabbix
        $Response = Invoke-ZabbixRequest -Method "item.create" -Params $Params -AuthToken $AuthToken
        Write-Host "Элемент создан: $($item.name)"
    }
}

# === Основная логика работы скрипта ===

param (
    [Parameter(Mandatory=$true)]
    [string]$Mode,    # Режим работы: экспорт или импорт
    
    [Parameter(Mandatory=$true)]
    [string]$File    # Путь к файлу для работы
)

if ($Mode -eq "export") {
    Export-ZabbixItems -FilePath $File
} elseif ($Mode -eq "import") {
    Import-ZabbixItems -FilePath $File
} else {
    Write-Host "Неверный режим. Используйте 'export' или 'import'." -ForegroundColor Red
}

```

##JAVA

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