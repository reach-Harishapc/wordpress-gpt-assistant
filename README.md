# 🤖 AI Assistant: GPT ChatBot — WordPress Plugin

A WordPress plugin that integrates an **AI-driven chat feature** powered by OpenAI's GPT models directly into your WordPress site. Features a customizable chat widget, admin settings panel, rate limiting, and XSS protection.

---

## ✨ Features

- **GPT Integration** — Powered by OpenAI's API (supports GPT-4, GPT-3.5, and newer models)
- **Customizable System Prompt** — Define the AI's personality and behavior from the admin panel
- **Customizable Appearance** — Configure header background color, icon color, and welcome message
- **Rate Limiting** — IP-based rate limiting (30 requests/minute) to prevent API abuse
- **XSS Protection** — Sanitized inputs with DOMPurify and WordPress `wp_kses_post`
- **AJAX Communication** — Seamless real-time chat without page reloads
- **Nonce Security** — WordPress nonce verification for all AJAX requests
- **Responsive Design** — Bootstrap 5 based chat widget that works on all devices
- **Admin Panel** — Full settings page for API key, model selection, and styling

## 🛠️ Tech Stack

| Layer       | Technology                           |
|-------------|--------------------------------------|
| Platform    | WordPress (PHP 8.2+)                 |
| AI          | OpenAI PHP Client (GPT API)          |
| Frontend    | Bootstrap 5.3, Font Awesome 6.5      |
| Security    | DOMPurify, WordPress Nonces          |
| HTTP Client | Guzzle, Symfony HTTP Client          |
| Package Mgr | Composer                             |

## 📁 Project Structure

```
wp-gpt-chatbot-2022/
├── ai-assistant.php                # Main plugin file — hooks, AJAX, settings
├── index.php                       # Security index
├── uninstall.php                   # Clean uninstall handler
├── composer.json                   # PHP dependencies (OpenAI client, Guzzle)
├── admin/
│   └── ai-assistant-admin-page.php # Admin settings page template
├── public/
│   ├── chat.php                    # Chat widget markup
│   ├── css/
│   │   ├── style.css               # Custom chat widget styles
│   │   ├── bootstrap.min.css       # Bootstrap 5.3
│   │   └── all.min.css             # Font Awesome 6.5
│   ├── js/
│   │   ├── script.js               # Chat logic & AJAX handler
│   │   ├── bootstrap.min.js        # Bootstrap JS
│   │   └── purify.min.js           # DOMPurify for XSS protection
│   ├── images/
│   │   ├── bot.png                 # Bot avatar
│   │   └── user.png                # User avatar
│   └── webfonts/                   # Font Awesome web fonts
└── .gitignore
```

## 🚀 Installation

### Prerequisites

- WordPress 6.4+
- PHP 8.2+
- [Composer](https://getcomposer.org/)
- OpenAI API key

### Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/wp-gpt-chatbot-2022.git

# Install PHP dependencies
cd wp-gpt-chatbot-2022
composer install
```

1. Upload the plugin folder to `/wp-content/plugins/`
2. Activate the plugin in **WordPress Admin → Plugins**
3. Go to **AI Assistant** in the admin menu
4. Enter your OpenAI API key and configure settings

## ⚙️ Admin Settings

| Setting            | Description                              | Default                         |
|--------------------|------------------------------------------|---------------------------------|
| API Key            | Your OpenAI API key                      | —                               |
| Model              | GPT model to use                         | `gpt-5`                        |
| System Prompt      | AI personality instruction               | "You are a helpful assistant."  |
| Welcome Message    | First message shown to users             | "How can I assist you today?"   |
| Header Background  | Chat header color                        | `#000000`                       |
| Icon Background    | Chat icon button color                   | `#000000`                       |

## 🔒 Security

- **Rate Limiting** — Max 30 requests per IP per minute using WordPress transients
- **Nonce Verification** — All AJAX requests verified with `wp_ajax` nonces
- **Input Sanitization** — User messages sanitized with `sanitize_text_field()`
- **Output Sanitization** — API responses cleaned with `wp_kses_post()` and DOMPurify
- **Message Length Limit** — Maximum 10,000 characters per message

---

> **Note:** This plugin was developed as a freelance project in 2022 to integrate GPT-powered AI chat capabilities into WordPress websites with enterprise-grade security.
