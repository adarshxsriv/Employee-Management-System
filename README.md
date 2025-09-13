# Employee Management System

A comprehensive web-based Employee Management System built with React.js, TypeScript, and Tailwind CSS.

## 🚀 Features

### 🔐 Authentication & Authorization
- Secure user authentication with role-based access control
- Three user roles: Admin, HR, and Employee
- Protected routes based on user permissions

### 👥 Employee Management
- Complete employee profile management
- Employee onboarding and offboarding
- Department and position tracking
- Contact information and emergency contacts

### ⏰ Attendance Tracking
- Real-time attendance monitoring
- Check-in/check-out functionality
- Attendance status tracking (Present, Absent, Late, Half-day)
- Weekly and monthly attendance reports

### 📅 Leave Management
- Leave request submission and approval workflow
- Multiple leave types (Sick, Vacation, Personal, Maternity, Paternity)
- Leave balance tracking
- Automated approval notifications

### ✅ Task Management
- Task assignment and tracking
- Priority levels (High, Medium, Low)
- Task status monitoring (Pending, In Progress, Completed)
- Due date management

### 📊 Performance Evaluation
- Performance review system
- Goal setting and tracking
- Achievement documentation
- Rating system with detailed feedback

### 💰 Payroll Processing
- Automated payroll calculations
- Salary breakdowns (Basic, Allowances, Deductions, Overtime)
- Payroll reports and export functionality
- Payment status tracking

### 📈 Dashboard & Analytics
- Interactive dashboard with key metrics
- Data visualization with charts and graphs
- Department-wise employee distribution
- Attendance trends and analytics

## 🛠️ Technologies Used

- **Frontend**: React.js, TypeScript, Tailwind CSS
- **Icons**: Lucide React
- **Charts**: Recharts
- **Routing**: React Router DOM
- **Date Handling**: date-fns
- **Build Tool**: Vite

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/employee-management-system.git
cd employee-management-system
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Demo Accounts

Use these credentials to test different user roles:

- **Admin**: admin@company.com / admin123
- **HR Manager**: hr@company.com / hr123
- **Employee**: john.doe@company.com / emp123

## 📦 Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 🚀 Deployment

### GitHub Pages

This project is configured for automatic deployment to GitHub Pages:

1. Push your code to the `main` branch
2. GitHub Actions will automatically build and deploy the project
3. Your site will be available at `https://yourusername.github.io/MY-Project/`

### Manual Deployment

1. Build the project: `npm run build`
2. Deploy the `dist` folder to your hosting provider

## 🎨 Features Overview

### Role-Based Access Control
- **Admin**: Full system access, user management, system configuration
- **HR**: Employee management, leave approvals, payroll processing
- **Employee**: Personal dashboard, attendance, leave requests, tasks

### Responsive Design
- Mobile-first approach
- Optimized for all screen sizes
- Modern UI with smooth animations

### Data Management
- Mock data for demonstration
- Easy integration with real backend APIs
- Type-safe data handling with TypeScript

## 🔧 Customization

### Adding New Features
1. Create new components in `src/components/`
2. Add new pages in `src/pages/`
3. Update routing in `src/App.tsx`
4. Add new data types in `src/types/`

### Styling
- Tailwind CSS for utility-first styling
- Custom components with consistent design system
- Easy theme customization

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For support, email support@yourcompany.com or create an issue in this repository.

## 🙏 Acknowledgments

- React.js team for the amazing framework
- Tailwind CSS for the utility-first CSS framework
- Lucide for the beautiful icons
- All contributors who helped make this project better