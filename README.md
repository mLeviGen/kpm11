# Лабораторна робота №11

### Тема: Неперервна доставка
### Мета: Ознайомитися з принципами і практиками неперервної доставки, сформувати навички роботи з хмарними сервісами Azure 

## Демонстрація роботи
Створення App Service (Web App)
![web app](imgs/web-app.jpg)

Створений проєкт 
![azure project](imgs/azure-project.jpg)

Живий сайт (дефолтна сторінка nginx)
![Сторінка сайту](imgs/alive.jpg)

Фрагмент коду воркфлоу для деплою:
```yml
deploy:
  runs-on: ubuntu-latest
  needs: build-and-publish
  steps:
    - uses: azure/login@v2
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}

    - name: Deploy to Azure Web App
      uses: azure/webapps-deploy@v2
      with:
        app-name: <app_service_name>
        images: ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}:latest

```

## Висновок
У ході лабораторної роботи було опрацьовано підхід неперервної доставки та відпрацьовано інтеграцію GitHub Actions із хмарними сервісами Azure. Було створено ресурсну групу та Azure App Service з розгортанням контейнера на плані Free, згенеровано Service Principal для доступу GitHub до підписки Azure та додано його облікові дані як секрет AZURE_CREDENTIALS у репозиторій. Також було розширено GitHub workflow, додавши job для авторизації в Azure та деплою Docker-образу з GitHub Container Registry (GHCR) у Azure App Service.
