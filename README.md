# Math Study Error Log System

A cybersecurity-style logging system for tracking your math learning progress. Log your mistakes, track your improvement, and master mathematical concepts with professional log analysis tools.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-18.x-61dafb.svg)

## 🎯 Features

- **Error Logging**: Track mistakes with timestamps and severity levels
- **Dashboard Analytics**: View statistics on errors, warnings, and successes
- **Filter System**: Filter logs by level (ERROR, WARN, SUCCESS)
- **Progress Tracking**: Mark topics as mastered
- **Cybersecurity Format**: Learn how real logs are structured

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/math-error-log.git
cd math-error-log
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## 📖 How to Use

1. **Add a Log Entry**: Fill in the form with your topic, question, and answers
2. **Mark Errors**: If you made a mistake, describe what went wrong
3. **Track Progress**: Use the dashboard to see your learning statistics
4. **Filter Logs**: Click filter buttons to view specific types of logs
5. **Review Regularly**: Go back to ERROR logs to reinforce weak areas

## 🛠️ Built With

- React 18
- Tailwind CSS
- Lucide React Icons

## 📝 Log Structure

Each log entry contains:
- `timestamp`: ISO 8601 format timestamp
- `level`: ERROR | WARN | SUCCESS
- `topic`: Main subject area
- `subtopic`: Specific concept
- `question`: The problem or question
- `error`: What went wrong (if applicable)
- `your_answer`: Your attempted answer
- `correct_answer`: The correct solution
- `severity`: HIGH | MEDIUM | LOW | NONE
- `retry_count`: Number of attempts
- `mastered`: Boolean mastery status

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

Inspired by cybersecurity logging systems and the need for better math study tools.

## 📧 Contact

Your Name - your.email@example.com

Project Link: [https://github.com/YOUR_USERNAME/math-error-log](https://github.com/YOUR_USERNAME/math-error-log)