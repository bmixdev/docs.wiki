`# === Настройки Zabbix API ===`
`$ZabbixURL = "http://zabbix-server/api_jsonrpc.php"`

`# === Запрос логина и пароля у пользователя ===`
`$ZabbixUser = Read-Host "Введите логин Zabbix"`
`$ZabbixPassword = Read-Host "Введите пароль Zabbix" -AsSecureString`
`$ZabbixPassword = [System.Net.NetworkCredential]::new('', $ZabbixPassword).Password`

`# === Функция для выполнения запросов к Zabbix API ===`
`function Invoke-ZabbixRequest {`
    `param (`
        `[string]$Method,`
        `[hashtable]$Params,`
        `[string]$AuthToken = $null`
    `)`

    `$Body = @{`
        `jsonrpc = "2.0"`
        `method  = $Method`
        `params  = $Params`
        `id      = 1`
    `}`

    `if ($AuthToken) {`
        `$Body["auth"] = $AuthToken`
    `}`

    `$Response = Invoke-RestMethod -Uri $ZabbixURL -Method Post -Body ($Body | ConvertTo-Json -Depth 10) -ContentType "application/json"`
    
    `if ($Response.error) {`
        `Write-Host "Ошибка API: $($Response.error.message) - $($Response.error.data)" -ForegroundColor Red`
        `exit`
    `}`
    
    `return $Response.result`
`}`

`# === Получение токена авторизации ===`
`$AuthToken = Invoke-ZabbixRequest -Method "user.login" -Params @{`
    `user     = $ZabbixUser`
    `password = $ZabbixPassword`
`}`

`Write-Host "Успешный вход! Токен: $AuthToken" -ForegroundColor Green`

`# === Переменные для метки и значения ===`
`$tagKey = "environment"  # Имя метки`
`$tagValue = "production" # Значение метки`

`# === Функция для экспорта элементов данных ===`
`function Export-ZabbixItems {`
    `param (`
        `[string]$FilePath`
    `)`

    `# Получаем элементы данных с фильтрацией по метке`
    `$Items = Invoke-ZabbixRequest -Method "item.get" -Params @{`
        `output       = "extend"`
        `selectTags   = "extend"`
        `filter       = @{ "tags" = @([ordered]@{ "tag" = $tagKey; "value" = $tagValue }) }`
    `} -AuthToken $AuthToken`

    `# Сохранение в файл JSON`
    `$Items | ConvertTo-Json -Depth 10 | Out-File $FilePath`
    `Write-Host "Данные успешно сохранены в $FilePath" -ForegroundColor Cyan`
`}`

`# === Функция для импорта элементов данных в Zabbix ===`
`function Import-ZabbixItems {`
    `param (`
        `[string]$FilePath`
    `)`

    `# Читаем данные из JSON-файла`
    `$ItemsToImport = Get-Content -Path $FilePath | ConvertFrom-Json`

    `foreach ($item in $ItemsToImport) {`
        `$Params = @{`
            `hostid = $item.hostid`
            `name   = $item.name`
            `key_   = $item.key_`
            `type   = $item.type`
            `value_type = $item.value_type`
            `delay  = $item.delay`
        `}`

        `# Создаем элементы в Zabbix`
        `$Response = Invoke-ZabbixRequest -Method "item.create" -Params $Params -AuthToken $AuthToken`
        `Write-Host "Элемент создан: $($item.name)"`
    `}`
`}`

`# === Основная логика работы скрипта ===`

`param (`
    `[Parameter(Mandatory=$true)]`
    `[string]$Mode,    # Режим работы: экспорт или импорт`
    
    `[Parameter(Mandatory=$true)]`
    `[string]$File    # Путь к файлу для работы`
`)`

`if ($Mode -eq "export") {`
    `Export-ZabbixItems -FilePath $File`
`} elseif ($Mode -eq "import") {`
    `Import-ZabbixItems -FilePath $File`
`} else {`
    `Write-Host "Неверный режим. Используйте 'export' или 'import'." -ForegroundColor Red`
`}`