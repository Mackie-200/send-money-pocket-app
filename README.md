# Wiremit - Send Money Abroad

A professional web application for Zimbabwean parents to send money to their children studying abroad in the UK and South Africa.

## 🚀 Live Demo

This application demonstrates a complete money transfer solution with real-time FX rates, transaction management, and a modern user interface.

## 📋 Features

### ✅ Account Management
- **Sign Up**: Create account with name, email, and secure password validation
- **Login**: Secure authentication with credential verification
- **Session Management**: Persistent login state with localStorage

### 💰 Send Money
- **Currency Support**: GBP (UK) and ZAR (South Africa)
- **Real-time FX Rates**: Live exchange rates from external API
- **Transaction Fees**: 10% for GBP, 20% for ZAR
- **Amount Validation**: Min $10, Max $10,000 with comprehensive validation
- **Accurate Calculations**: All amounts rounded UP for precision
- **Transaction Summary**: Clear breakdown of fees, exchange rates, and final amounts

### 📱 Dashboard Features
- **Ads Carousel**: Rotating promotional content with 4+ advertisements
- **Transaction History**: Paginated history with 15+ mock transactions
- **Filtering**: Filter transactions by status (completed, pending, failed)
- **Statistics**: Summary of total transactions, amounts sent, and fees

### 🎨 User Experience
- **Mobile Responsive**: Optimized for all device sizes
- **Accessibility**: WCAG compliant with keyboard navigation and screen reader support
- **Modern UI**: Clean, professional design with smooth animations
- **Loading States**: Clear feedback for all user actions
- **Error Handling**: Comprehensive validation and error messages

## 🛠 Technical Stack

- **Frontend**: React 18.2.0
- **Routing**: React Router DOM 6.3.0
- **HTTP Client**: Axios 0.27.2
- **Icons**: Lucide React 0.263.1
- **Styling**: Custom CSS with CSS Grid and Flexbox
- **Storage**: localStorage for demo purposes

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd send-money-pocket-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

## 🏗 Architecture & Design Decisions

### Component Structure
```
src/
├── App.js                 # Main app with routing and auth state
├── App.css               # Global styles and responsive design
├── components/
│   ├── Login.js          # Authentication form
│   ├── SignUp.js         # User registration form
│   ├── Dashboard.js      # Main dashboard layout
│   ├── SendMoney.js      # Money transfer functionality
│   ├── AdsCarousel.js    # Promotional content carousel
│   └── TransactionHistory.js # Transaction management
└── index.js              # React app entry point
```

### Data Flow
1. **Authentication**: User credentials stored in localStorage
2. **FX Rates**: Real-time data fetched from external API
3. **Transactions**: Mock data with localStorage persistence
4. **State Management**: React hooks for local component state

### Storage Strategy
**Choice: localStorage**
- **Pros**: Simple implementation, no backend required, data persists across sessions
- **Cons**: Limited to single browser, not suitable for production
- **Justification**: Perfect for technical interview demonstration while showing understanding of data persistence concepts

### Multiple Account Support
**Decision: Single active user with multiple stored accounts**
- Users can create multiple accounts
- Only one user can be logged in at a time
- Account switching requires logout/login
- **Rationale**: Simplifies demo while showing multi-user capability

## 🔒 Security Considerations

### Current Implementation (Demo)
- Client-side validation for all inputs
- XSS prevention through React's built-in escaping
- Input sanitization for amount fields
- Secure password requirements (length, complexity)

### Production Recommendations
- **Authentication**: JWT tokens with secure HTTP-only cookies
- **Password Storage**: bcrypt hashing with salt
- **HTTPS**: SSL/TLS encryption for all communications
- **CSRF Protection**: Anti-CSRF tokens for state-changing operations
- **Rate Limiting**: API rate limiting to prevent abuse
- **Input Validation**: Server-side validation for all inputs
- **Audit Logging**: Transaction and security event logging

## 🌍 FX Rates Integration

### API Details
- **Endpoint**: `https://68976304250b078c2041c7fc.mockapi.io/api/wiremit/InterviewAPIS`
- **Format**: Array of currency objects `[{"USD": 1}, {"GBP": 0.74}, {"ZAR": 17.75}]`
- **Processing**: Extracts rates into flat object for easy access
- **Fallback**: Hardcoded rates if API fails
- **Refresh**: Manual refresh button with loading states

### Rate Extraction Logic
```javascript
const rates = {};
data.forEach(item => {
  const currency = Object.keys(item)[0];
  rates[currency] = item[currency];
});
```

## 📊 Transaction Fee Structure

### Current Fees
- **GBP (UK)**: 10% of send amount
- **ZAR (South Africa)**: 20% of send amount

### Extensibility Design
The fee structure is designed for easy expansion:
```javascript
const config = {
  fees: {
    GBP: 0.10,
    ZAR: 0.20,
    // Easy to add new currencies
    EUR: 0.08,
    AUD: 0.12
  }
};
```

### Future Enhancements
- Payment method-based fees (bank transfer vs card)
- Volume-based discounts
- Promotional rates for students
- Dynamic fee calculation based on market conditions

## 🚀 Scalability Considerations

### Adding New Countries
1. **Currency Support**: Add new currency codes to config
2. **Fee Structure**: Define fees for new currencies
3. **UI Updates**: Add country flags and names
4. **Validation**: Update amount limits per country
5. **Compliance**: Add regulatory requirements per jurisdiction

### Adding New Features
- **Mobile App**: React Native with shared business logic
- **Payment Methods**: Credit cards, bank accounts, mobile money
- **Recipient Management**: Save and manage recipient details
- **Notifications**: Email/SMS transaction confirmations
- **KYC/AML**: Identity verification and compliance
- **Multi-language**: Internationalization support

### Technical Scaling
- **Backend**: Node.js/Express or Python/Django API
- **Database**: PostgreSQL for transactions, Redis for sessions
- **File Storage**: AWS S3 for documents
- **Monitoring**: Application performance monitoring
- **CI/CD**: Automated testing and deployment

## 🧪 Testing Strategy

### Current Testing
- Manual testing across different browsers
- Responsive design testing on various screen sizes
- Accessibility testing with keyboard navigation

### Recommended Testing
- **Unit Tests**: Component logic and utility functions
- **Integration Tests**: API integration and data flow
- **E2E Tests**: Complete user journeys
- **Performance Tests**: Load testing for high traffic
- **Security Tests**: Penetration testing and vulnerability scanning

## 📱 Mobile Responsiveness

### Breakpoints
- **Desktop**: 1200px+ (Grid layout)
- **Tablet**: 768px-1199px (Responsive grid)
- **Mobile**: <768px (Single column)

### Mobile Optimizations
- Touch-friendly button sizes (44px minimum)
- Simplified navigation for small screens
- Optimized form layouts
- Swipe gestures for carousel
- Reduced animation on mobile for performance

## ♿ Accessibility Features

### WCAG 2.1 Compliance
- **Color Contrast**: Minimum 4.5:1 ratio for text
- **Keyboard Navigation**: Full keyboard accessibility
- **Screen Readers**: Semantic HTML and ARIA labels
- **Focus Management**: Clear focus indicators
- **Alternative Text**: Descriptive labels for interactive elements

### Inclusive Design
- **High Contrast Mode**: Support for user preferences
- **Reduced Motion**: Respects prefers-reduced-motion
- **Font Scaling**: Responsive text sizing
- **Error Messages**: Clear, actionable error descriptions

## 🔄 Future Roadmap

### Phase 1: Core Features (Current)
- ✅ Account creation and login
- ✅ Send money functionality
- ✅ Transaction history
- ✅ FX rates integration

### Phase 2: Enhanced Features
- [ ] Email notifications
- [ ] Transaction receipts
- [ ] Recipient management
- [ ] Transaction tracking

### Phase 3: Advanced Features
- [ ] Mobile application
- [ ] Multiple payment methods
- [ ] KYC/AML compliance
- [ ] Multi-currency wallets

### Phase 4: Enterprise Features
- [ ] Business accounts
- [ ] Bulk transfers
- [ ] API for third-party integration
- [ ] Advanced analytics

## 📞 Support & Contact

For technical questions or demo requests, please contact the development team.

## 📄 License

This project is created for technical interview purposes and demonstrates professional web development capabilities.

---

**Built with ❤️ for Wiremit Technical Interview**
