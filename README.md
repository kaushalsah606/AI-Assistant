<div align="center">

# 🤖 AI Chat Assistant - Universal SaaS Platform

### *White-Label AI Assistant for Any Business*

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/kaushalsah606)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/kaushalsah606)
[![Made with Love](https://img.shields.io/badge/Made%20with-❤️-red.svg)](https://github.com/kaushalsah606)

[Features](#-features) • [Demo](#-demo) • [Quick Start](#-quick-start) • [Configuration](#-configuration) • [Documentation](#-documentation)

---

</div>

## 📖 Overview

A **production-ready**, **fully customizable** AI chat assistant that can be deployed for **any business** in minutes. This single-file application supports **5 major AI providers** and automatically adapts its personality based on your business type, industry, and audience.

### ✨ Why Choose This?

- 🎯 **Zero Dependencies** - Single HTML file, no build process required
- 🔄 **Multi-AI Support** - DeepSeek, OpenAI, Claude, Grok, Perplexity
- 🎨 **White-Label Ready** - Complete business customization
- 🧠 **Smart AI Adaptation** - Auto-generates perfect AI personality
- 📱 **Responsive Design** - Works on all devices
- 🚀 **Deploy Anywhere** - Static hosting, CDN, or local

---

## 🌟 Features

### 🤖 **Multi-AI Provider Support**
- ✅ **DeepSeek** - Fast & cost-effective
- ✅ **OpenAI (ChatGPT)** - GPT-4o, GPT-4 Turbo, GPT-3.5
- ✅ **Anthropic (Claude)** - Claude 3.5 Sonnet, Opus, Haiku
- ✅ **Grok (xAI)** - Real-time web search capabilities
- ✅ **Perplexity** - Sonar models with web integration

Switch between providers by changing **one line** in configuration!

### 🎨 **Dynamic Business Adaptation**

The AI automatically adapts to your business:

| Business Type | AI Behavior |
|--------------|-------------|
| **E-commerce** | Product-focused sales assistant |
| **Healthcare** | Empathetic patient support |
| **Education** | Patient, encouraging teacher |
| **Legal** | Formal professional consultant |
| **SaaS** | Technical support specialist |
| **Hospitality** | Friendly service assistant |

### 🎭 **AI Personality Customization**

Configure AI personality through simple settings:

```javascript
aiPersonality: {
    tone: 'professional',        // 7 options
    style: 'concise',           // 5 options
    formality: 'balanced',      // 3 options
    responseLength: 'medium'    // 3 options
}
```

### 🛡️ **Built-in Security & Quality**

- ✅ Rate limiting (configurable)
- ✅ Request timeout protection
- ✅ Error handling for all providers
- ✅ API key security patterns
- ✅ Conversation history management
- ✅ Input validation

### 🎨 **Professional UI/UX**

- 📱 Fully responsive design
- 🌓 Dark mode support (optional)
- ⚡ Auto-resizing textarea
- 💬 Smooth animations
- 🎯 Accessibility features
- 🎨 Customizable color themes

---

## 🚀 Quick Start

### 1️⃣ Download & Setup

```bash
# Clone the repository
git clone https://github.com/kaushalsah606/AI-Assistant.git
cd AI-Assistant

# Open index.html in any text editor
```

### 2️⃣ Configure Your Business

Edit the `CONFIG` section in `index.html` (around line 323):

```javascript
business: {
    name: 'YourCompany',
    type: 'ecommerce',           // Your business type
    industry: 'Fashion',
    sector: 'B2C',
    
    nature: {
        primary: 'sales',
        audience: 'customers',
        expertise: 'Fashion products and styling'
    },
    
    aiPersonality: {
        tone: 'friendly',
        style: 'concise',
        responseLength: 'medium'
    }
}
```

### 3️⃣ Add Your API Key

```javascript
providers: {
    deepseek: {
        enabled: true,
        apiKey: 'sk-YOUR-ACTUAL-API-KEY-HERE',  // Replace this
        // ...
    }
}
```

### 4️⃣ Launch

```bash
# Simply open in browser
open index.html

# OR use a local server
python -m http.server 8000
# Visit: http://localhost:8000
```

**That's it!** 🎉 Your AI assistant is ready!

---

## ⚙️ Configuration

### 🔑 Get API Keys

| Provider | Get API Key | Free Tier |
|----------|-------------|-----------|
| **DeepSeek** | [platform.deepseek.com](https://platform.deepseek.com/) | ✅ Yes |
| **OpenAI** | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | ❌ Pay-as-you-go |
| **Anthropic** | [console.anthropic.com](https://console.anthropic.com/) | ✅ Free credits |
| **Grok** | [x.ai](https://x.ai/) | 🔶 Beta access |
| **Perplexity** | [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) | ✅ Yes |

### 🎯 Business Types Supported

Choose from these pre-configured business types:

- `service` - General service businesses
- `product` - Product-based businesses
- `education` - Schools, courses, tutoring
- `healthcare` - Medical, wellness, therapy
- `ecommerce` - Online stores
- `saas` - Software as a Service
- `consulting` - Professional consulting
- `finance` - Financial services
- `legal` - Law firms, legal services
- `real-estate` - Property services
- `hospitality` - Hotels, restaurants
- `other` - Custom business

### 🎨 Theme Customization

```javascript
theme: {
    primary: '#8bc34a',      // Your brand color
    primaryDark: '#7cb342',
    primaryLight: '#9ccc65',
    // ... more colors
}
```

### 📊 Complete Configuration Example

<details>
<summary>Click to see full configuration example for an E-commerce Store</summary>

```javascript
const CONFIG = {
    business: {
        name: 'FashionHub',
        tagline: 'Your Style Assistant',
        type: 'ecommerce',
        industry: 'Fashion Retail',
        sector: 'B2C',
        
        nature: {
            primary: 'sales',
            services: ['product info', 'styling advice', 'order support'],
            audience: 'customers',
            expertise: 'Fashion products, trends, and styling recommendations'
        },
        
        aiPersonality: {
            tone: 'friendly',
            style: 'conversational',
            language: 'english',
            formality: 'casual',
            responseLength: 'medium'
        },
        
        contact: {
            website: 'https://fashionhub.com',
            email: 'support@fashionhub.com',
            phone: '+1-800-FASHION',
            address: '123 Fashion Street, NY'
        },
        
        operational: {
            hours: '24/7',
            timezone: 'EST',
            responseTime: 'instant',
            languages: ['English', 'Spanish']
        }
    },
    
    activeProvider: 'openai',
    
    providers: {
        openai: {
            enabled: true,
            apiKey: 'sk-proj-your-key',
            model: 'gpt-4o',
            temperature: 0.7,
            maxTokens: 500
        }
    },
    
    ui: {
        placeholder: 'Ask about our products, styles, or orders...',
        theme: {
            primary: '#FF6B6B',
            primaryDark: '#EE5A5A',
            primaryLight: '#FF7F7F'
        }
    }
};
```

</details>

---

## 📚 Documentation

### 🔄 Switching AI Providers

Change the active provider in one line:

```javascript
// Use DeepSeek
activeProvider: 'deepseek',

// Switch to ChatGPT
activeProvider: 'openai',

// Try Claude
activeProvider: 'anthropic',
```

The system automatically handles all API differences!

### 🧠 How AI Adaptation Works

The system generates a custom AI prompt based on your configuration:

```
1. Business Type → Determines expertise area
2. Audience → Adapts communication style
3. Tone → Sets personality (friendly, formal, etc.)
4. Style → Controls response format
5. Sector (B2B/B2C) → Focuses on value vs experience
```

**Example Generated Prompts:**

<details>
<summary>E-commerce (B2C, Friendly, Sales)</summary>

```
You are an AI assistant for FashionHub, specializing in Fashion products, trends, 
and styling recommendations.

Your primary role is to assist customers with product information, recommendations, 
and purchase decisions.

You are communicating with customers. Be helpful, friendly, and solution-oriented.

Be warm, friendly, and approachable. Keep responses SHORT, CONCISE, and TO THE POINT. 
Provide balanced responses (2-4 sentences) unless more detail is requested.

Focus on user experience, benefits, and customer satisfaction. You can assist with: 
product info, styling advice, order support. FashionHub operates 24/7.

Always be helpful, accurate, and respectful. Prioritize user satisfaction and 
provide value in every interaction.
```

</details>

<details>
<summary>Healthcare (B2C, Empathetic, Support)</summary>

```
You are an AI assistant for HealthCare Plus, specializing in Patient support 
and medical information.

Your primary role is to provide excellent customer support, answer questions, 
and resolve issues.

You are communicating with patients. Be empathetic, clear, and supportive.

Demonstrate empathy and understanding. Use simple language and avoid jargon.
Provide balanced responses (2-4 sentences) unless more detail is requested.

Focus on user experience, benefits, and customer satisfaction. Always be helpful, 
accurate, and respectful. Prioritize user satisfaction and provide value in 
every interaction.
```

</details>

### 📊 Rate Limiting

Configure rate limiting to prevent API abuse:

```javascript
rateLimit: {
    enabled: true,
    maxRequestsPerMinute: 5,  // Adjust as needed
    storageKey: 'app_rate_limit'
}
```

### 🎨 Advanced Customization

<details>
<summary>Custom System Prompt Override</summary>

```javascript
ai: {
    customPrompt: `Your custom prompt here that overrides auto-generation`,
    // This takes precedence over auto-generated prompts
}
```

</details>

<details>
<summary>Debug Mode</summary>

```javascript
dev: {
    debug: true,           // Enable console logging
    logApiCalls: true      // Log API requests/responses
}
```

</details>

---

## 🛠️ Tech Stack

- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Architecture**: Object-Oriented, Class-based
- **APIs**: RESTful integration with 5 AI providers
- **Storage**: LocalStorage for conversations & rate limiting
- **Styling**: CSS Variables for theming
- **Compatibility**: All modern browsers

**Zero Dependencies** - No frameworks, no build tools, no complexity!

---

## 📦 Deployment

### Static Hosting

Deploy to any static hosting service:

```bash
# Netlify
netlify deploy

# Vercel
vercel deploy

# GitHub Pages
git push origin main
```

### CDN Deployment

```html
<!-- Simply upload index.html to your CDN -->
<script src="https://cdn.yoursite.com/ai-assistant.html"></script>
```

### Docker (Optional)

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

---

## 🎯 Use Cases

### Perfect For:

- ✅ **E-commerce** - Product recommendations & support
- ✅ **SaaS Companies** - Customer onboarding & help
- ✅ **Educational Platforms** - Student tutoring
- ✅ **Healthcare** - Patient support & information
- ✅ **Real Estate** - Property inquiries
- ✅ **Consulting Firms** - Client engagement
- ✅ **Restaurants** - Reservations & menu info
- ✅ **Legal Services** - Initial consultations
- ✅ **Financial Services** - Account support
- ✅ **Any Business** - General customer service

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow existing code style
- Test with multiple AI providers
- Update documentation
- Add comments for complex logic

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**You are free to:**
- ✅ Use commercially
- ✅ Modify
- ✅ Distribute
- ✅ Private use

---

## 🙏 Credits

### 👨‍💻 Developer

<div align="center">

**Developed with ❤️ by [@kaushalsah606](https://github.com/kaushalsah606)**

[![GitHub](https://img.shields.io/badge/GitHub-kaushalsah606-181717?style=for-the-badge&logo=github)](https://github.com/kaushalsah606)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/kaushalsah606)
[![Twitter](https://img.shields.io/badge/Twitter-Follow-1DA1F2?style=for-the-badge&logo=twitter)](https://twitter.com/kaushalsah606)

</div>

### 🌟 Acknowledgments

- OpenAI for GPT models
- Anthropic for Claude
- DeepSeek for affordable AI
- xAI for Grok
- Perplexity for search-enhanced AI
- All open-source contributors

---

## 📞 Support

Need help? We're here for you!

- � **Issues**: [GitHub Issues](https://github.com/kaushalsah606/AI-Assistant/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/kaushalsah606/AI-Assistant/discussions)
- 📖 **Documentation**: [Wiki](https://github.com/kaushalsah606/AI-Assistant/wiki)
- 💻 **GitHub**: [@kaushalsah606](https://github.com/kaushalsah606)

---

## 🗺️ Roadmap

### 🎯 Version 2.1 (Planned)
- [ ] Multi-language support
- [ ] Voice input/output
- [ ] File upload capability
- [ ] Advanced analytics dashboard
- [ ] Custom webhook integration

### 🚀 Version 3.0 (Future)
- [ ] Admin panel UI
- [ ] Multi-user support
- [ ] Conversation analytics
- [ ] A/B testing framework
- [ ] Plugin system

---

## 📊 Statistics

<div align="center">

![GitHub stars](https://img.shields.io/github/stars/kaushalsah606/AI-Assistant?style=social)
![GitHub forks](https://img.shields.io/github/forks/kaushalsah606/AI-Assistant?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/kaushalsah606/AI-Assistant?style=social)

</div>

---

## ⭐ Star History

If you find this project useful, please consider giving it a ⭐️!

[![Star History Chart](https://api.star-history.com/svg?repos=kaushalsah606/AI-Assistant&type=Date)](https://star-history.com/#kaushalsah606/AI-Assistant&Date)

---

<div align="center">

### 💖 Show Your Support

Give a ⭐️ if this project helped you!

**Made with ❤️ by [@kaushalsah606](https://github.com/kaushalsah606)**

[⬆ Back to Top](#-ai-chat-assistant---universal-saas-platform)

---

### ⚠️ Copyright Notice

**© 2026 [@kaushalsah606](https://github.com/kaushalsah606). All Rights Reserved.**

**Do not copy, modify, or distribute this project without proper credit and attribution to the original author.**

If you use this project, please:
- ⭐ Star this repository
- 📝 Credit [@kaushalsah606](https://github.com/kaushalsah606) in your project
- 🔗 Link back to [https://github.com/kaushalsah606/AI-Assistant](https://github.com/kaushalsah606/AI-Assistant)

</div>
