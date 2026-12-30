# ☕ Get Me A Chai

### Support Creators. Fuel Creativity. Share a Chai!

Get Me A Chai is a full-stack crowdfunding platform that allows creators to receive financial support from their fans, followers, and supporters. Users can create their profiles and receive contributions to support their creative projects and work.

The platform provides a simple way for supporters to contribute money and send messages to their favourite creators.

---

## 🚀 Features

- 🔐 **User Authentication** – Secure login using Google and GitHub.
- 👤 **User Profiles** – Individual creator profiles with unique usernames.
- 💰 **Crowdfunding** – Receive financial contributions from supporters.
- 💳 **Razorpay Integration** – Payment gateway integration for online transactions.
- 📊 **Dashboard** – Manage creator information and payment details.
- 💬 **Support Messages** – Supporters can send messages along with contributions.
- 🗄️ **Database Integration** – Store user and payment information using MongoDB.
- 📱 **Responsive UI** – Modern and user-friendly interface.
- ⚡ **Fast Performance** – Built with Next.js and React.

---

## 🛠️ Tech Stack

### Frontend
- Next.js
- React.js
- Tailwind CSS
- JavaScript

### Backend
- Next.js API Routes
- Node.js

### Database
- MongoDB
- Mongoose

### Authentication
- NextAuth.js
- Google OAuth
- GitHub OAuth

### Payment Gateway
- Razorpay

### Development Tools
- Visual Studio Code
- npm
- Git & GitHub

---

## 📂 Project Structure

```text
Get-Me-A-Chai/
│
├── actions/
│   └── useractions.js
│
├── app/
│   ├── [username]/
│   ├── about/
│   ├── api/
│   │   ├── auth/
│   │   └── razorpay/
│   ├── dashboard/
│   ├── login/
│   ├── globals.css
│   ├── layout.js
│   └── page.js
│
├── components/
│   ├── Dashboard.js
│   ├── Footer.js
│   ├── Navbar.js
│   ├── PaymentPage.js
│   └── SessionWrapper.js
│
├── db/
│   └── connectDb.js
│
├── models/
│   ├── Payment.js
│   └── User.js
│
├── public/
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/shivamagrahari912/Get-Me-A-Chai.git
```

### 2. Navigate to Project Directory

```bash
cd Get-Me-A-Chai
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env.local` file in the root directory and add the following variables:

```env
MONGO_URI=your_mongodb_connection_string

GITHUB_ID=your_github_client_id
GITHUB_SECRET=your_github_client_secret

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

NEXTAUTH_SECRET=your_nextauth_secret

NEXT_PUBLIC_URL=http://localhost:3000
```

Configure the required OAuth credentials and MongoDB connection before running the application.

Add your Razorpay credentials wherever required by the payment integration. Never expose secret keys publicly.

### 5. Start Development Server

```bash
npm run dev
```

### 6. Open in Browser

Visit:

```text
http://localhost:3000
```

---

## 💡 How It Works

1. Users visit the Get Me A Chai website.
2. Creators log in using their supported authentication provider.
3. Creators can access their dashboard.
4. Supporters visit a creator's unique profile.
5. Supporters enter their contribution amount and message.
6. Payments are processed through the Razorpay integration.
7. Payment information is stored in the MongoDB database.

---

## 🔮 Future Improvements

- Email notifications for successful contributions.
- Advanced creator analytics.
- Payment history and transaction reports.
- Improved creator profile customization.
- Additional payment options.
- Enhanced security and payment management.

---

## 🎯 Project Objective

The main objective of Get Me A Chai is to provide creators with an easy-to-use platform where they can receive financial support from their communities.

It aims to connect creators and supporters through a simple and accessible crowdfunding experience.

---

## 👨‍💻 Author

**Shivam Agrahari**

---

## ⭐ Support

If you like this project, don't forget to give it a ⭐ on GitHub!

Your support and feedback are appreciated.

---

**Made with ❤️ using Next.js, React.js and MongoDB.**