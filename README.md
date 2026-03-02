# WiFi Bill Manager

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.x-blue?style=for-the-badge&logo=flutter" alt="Flutter">
  <img src="https://img.shields.io/badge/State%20Management-GetX-blueviolet?style=for-the-badge" alt="GetX">
  <img src="https://img.shields.io/badge/Backend-Supabase-green?style=for-the-badge&logo=supabase" alt="Supabase">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License">
</p>

**WiFi Bill Manager** is a high-performance, professional-grade mobile application designed to simplify the management of WiFi/ISP services. Built with **Flutter**, **GetX**, and **Supabase**, it provides ISP owners with a centralized platform to track clients, manage billing, and analyze financial performance in real-time.

---

## ✨ Key Features

### 📊 Intelligent Dashboard & Analytics

- **Financial Overview**: Instant visibility into total expected revenue, actual collections, and outstanding dues.
- **Collection Efficiency**: Modern charts that track your business growth and revenue capture rate.
- **Client Breakdown**: Analyze your business with detailed status reports (Paid vs. Unpaid clients).

### 👥 Advanced Client Management

- **Detailed Profiles**: Store subscriber info including names, IP/MAC addresses, and package details.
- **Simplified Tracking**: Quickly add, edit, or remove clients with a streamlined UI.
- **Joining History**: Keep track of when users joined your service to manage renewals effectively.

### 🧾 Professional Billing System

- **Payment Tracking**: Mark bills as Paid, Unpaid, or Partially Paid.
- **History Logs**: Access complete payment histories for individual clients to resolve disputes easily.
- **Smart Reminders**: Identify outstanding payments at a glance.

### ⚙️ Modern UX & Global Readiness

- **Multi-language Support**: Fully localized in **English** and **Bengali (বাংলা)**.
- **Theming**: Premium **Dark Mode** and **Light Mode** support to suit user preferences.
- **Automatic Updates**: Built-in system that checks for the latest version on GitHub at startup, ensuring all users stay current.
- **Secure Authentication**: Robust login system with Email/Password and **Google Sign-In** powered by Supabase.

---

## 📱 Screenshots

<div align="center">

|                   Login                   |                   Signup                   |                   Home                   |
| :---------------------------------------: | :----------------------------------------: | :--------------------------------------: |
| <img src="images/login.jpg" width="200"/> | <img src="images/signup.jpg" width="200"/> | <img src="images/home.jpg" width="200"/> |

|                   Client                   |                   Profile                   |                   Analytics                   |
| :----------------------------------------: | :-----------------------------------------: | :-------------------------------------------: |
| <img src="images/client.jpg" width="200"/> | <img src="images/profile.jpg" width="200"/> | <img src="images/analytics.jpg" width="200"/> |

</div>

---

## 🛠️ Technology Stack

| Category                 | Technology                                |
| ------------------------ | ----------------------------------------- |
| **Framework**            | Flutter (Dart)                            |
| **State Management**     | GetX (High performance & low boilerplate) |
| **Database & Auth**      | Supabase (PostgreSQL engine)              |
| **Local Storage**        | GetStorage                                |
| **Networking**           | HTTP, GitHub API                          |
| **Internationalization** | GetX translations                         |
| **Animations**           | Flutter Material 3 design system          |

---

## 🚀 Getting Started

### Prerequisites

Before running the project, ensure you have the following installed:

- **Flutter SDK** (3.x or later)
- **Dart SDK** (3.x or later)
- **Android SDK** / **Xcode** (for iOS)
- **Supabase Account** (Free tier works)

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/yourusername/wifi-bill-manager.git
   cd wifi-bill-manager
   ```

2. **Install dependencies:**

   ```bash
   flutter pub get
   ```

3. **Configure Supabase:**
   - Create a new project at [Supabase](https://supabase.com)
   - Create the required tables (see Database Schema below)
   - Copy your Supabase URL and Anon Key

4. **Update configuration:**
   - Navigate to `lib/core/constants/`
   - Update `supabase_config.dart` with your credentials

5. **Run the app:**
   ```bash
   flutter run
   ```

---

## 🗄️ Supabase Database Schema

Create the following tables in your Supabase project:

### Clients Table

```sql
create table clients (
  id uuid default uuid_generate_v4() primary key,
  name text not null,
  email text unique,
  phone text,
  ip_address text,
  mac_address text,
  package_name text,
  package_price numeric,
  join_date date,
  status text default 'active',
  created_at timestamp with time zone default timezone('utc'::text, now())
);
```

### Bills Table

```sql
create table bills (
  id uuid default uuid_generate_v4() primary key,
  client_id uuid references clients(id) on delete cascade,
  amount numeric not null,
  status text default 'unpaid',
  due_date date,
  paid_date timestamp with time zone,
  created_at timestamp with time zone default timezone('utc'::text, now())
);
```

### Enable RLS Policies

```sql
-- Enable Row Level Security
alter table clients enable row level security;
alter table bills enable row level security;

-- Create policies (adjust as needed for your use case)
create policy "Enable all access for authenticated users" on clients for all using (auth.role() = 'authenticated');
create policy "Enable all access for authenticated users" on bills for all using (auth.role() = 'authenticated');
```

---

## 📁 Project Structure

```
wifi-bill-manager/
├── lib/
│   ├── core/
│   │   ├── constants/         # App constants and configurations
│   │   ├── theme/             # Theme configuration (light/dark)
│   │   └── utils/             # Utility functions
│   ├── data/
│   │   ├── models/            # Data models
│   │   ├── providers/         # API/Supabase providers
│   │   └── repositories/      # Data repositories
│   ├── modules/
│   │   ├── auth/              # Authentication module
│   │   ├── dashboard/         # Dashboard & Analytics
│   │   ├── clients/           # Client management
│   │   └── bills/             # Billing management
│   ├── routes/                # App routing
│   └── main.dart              # App entry point
├── images/                    # App screenshots
├── pubspec.yaml               # Dependencies
└── README.md                  # This file
```

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

<p align="center">Built with ❤️ using Flutter & Supabase</p>
