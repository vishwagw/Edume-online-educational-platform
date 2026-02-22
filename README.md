# EduConnect - Online Educational Platform

A comprehensive web-based educational platform for online courses, live classes, and educational services.

## Features

- **Dual Sign-up System**: Separate registration for tutors and students
- **Course Management**: Upload and sell courses for self-paced learning
- **Live Classes**: Real-time classes via Zoom/MS Teams integration
- **Flexible Learning**: Self-paced courses, individual classes, and group classes
- **Ratings & Reviews**: Students can rate courses and classes
- **Kids Classes**: Dedicated programs for children
- **Bilingual Support**: English and Sinhala language support
- **Payment Integration**: Secure course and class payment processing
- **Dashboard**: Separate dashboards for tutors and students

## Tech Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** for database
- **JWT** for authentication
- **Multer** for file uploads
- **Stripe** for payments
- **Socket.io** for real-time notifications

### Frontend
- **React.js** with Hooks
- **Redux** for state management
- **Tailwind CSS** for styling
- **Axios** for API calls
- **i18next** for internationalization (English/Sinhala)

### Infrastructure
- **Docker** for containerization
- **AWS S3** for file storage (optional)

## Project Structure

```
educa-platform/
├── backend/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── utils/
│   ├── config/
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── utils/
│   │   ├── context/
│   │   ├── i18n/
│   │   └── App.jsx
│   └── package.json
├── docs/
├── docker-compose.yml
└── README.md
```

## Quick Start

### Prerequisites
- Node.js >= 14
- MongoDB >= 4.4
- npm or yarn

### Installation & Setup

See [SETUP.md](docs/SETUP.md) for detailed instructions.

## API Documentation

See [API.md](docs/API.md) for complete API reference.

## Database Schema

See [SCHEMA.md](docs/SCHEMA.md) for database design.

## License

MIT

## Support

For issues and questions, contact: support@educonnect.com
