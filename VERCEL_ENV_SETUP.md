# 🔧 Vercel Environment Variables Setup

## 🚨 **Проблема: Square API 401 Unauthorized**

Ошибка возникает потому что неправильно настроены переменные окружения в Vercel.

## 🔑 **Правильные переменные окружения:**

### **Для Sandbox (тестирование):**
```bash
NODE_ENV=production
SQUARE_APP_ID=sq0idp-jXJquQQ4uPG0_NwR7DL86Q
SQUARE_APP_SECRET=your_square_app_secret_here
SQUARE_ENV=sandbox
LOCATION_ID=MLY8189GETHQB
MERCHANT_ID=MLJSE2F6EE60D
```

### **Для Production (реальные платежи):**
```bash
NODE_ENV=production
SQUARE_APP_ID=sq0idp-jXJquQQ4uPG0_NwR7DL86Q
SQUARE_ACCESS_TOKEN=your_production_access_token_here
SQUARE_ENV=production
LOCATION_ID=MLY8189GETHQB
MERCHANT_ID=your_production_merchant_id
```

## 📋 **Как настроить в Vercel:**

### **1. Откройте Vercel Dashboard:**
- Перейдите на https://vercel.com/dashboard
- Найдите проект `zorina-web-payment`

### **2. Откройте Settings:**
- Нажмите на проект
- Перейдите в **Settings** → **Environment Variables**

### **3. Добавьте/Обновите переменные:**

| Name | Value | Environment |
|------|-------|-------------|
| `NODE_ENV` | `production` | Production |
| `SQUARE_APP_ID` | `sq0idp-jXJquQQ4uPG0_NwR7DL86Q` | Production |
| `SQUARE_APP_SECRET` | `your_square_app_secret_here` | Production |
| `SQUARE_ENV` | `sandbox` | Production |
| `LOCATION_ID` | `MLY8189GETHQB` | Production |
| `MERCHANT_ID` | `MLJSE2F6EE60D` | Production |

### **4. Сохраните и переразверните:**
- Нажмите **Save**
- Переразверните проект

## 🔄 **Переразвертывание:**

```bash
vercel --prod
```

## ✅ **Проверка:**

### **Health Check:**
```bash
curl https://your-domain.vercel.app/api/health
```

### **Search Test:**
```bash
curl "https://your-domain.vercel.app/api/search-customers?phoneNumber=6287893902"
```

**Если все настроено правильно, вы увидите реальных клиентов вместо mock данных!**

## 🎯 **Важно:**

- **SQUARE_ENV=sandbox** - для тестирования
- **SQUARE_ENV=production** - для реальных платежей
- **SQUARE_APP_SECRET** - для sandbox
- **SQUARE_ACCESS_TOKEN** - для production
