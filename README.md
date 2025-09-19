# Library Management System Database

## 📚 Overview

The Library Management System Database is a comprehensive relational database designed to efficiently manage library operations, including book tracking, member management, loan systems, and financial transactions. This robust system ensures data integrity while providing a solid foundation for library management applications.

## 🌟 Features

- **Complete Member Management**: Track library members with detailed information and membership status
- **Comprehensive Book Catalog**: Manage books with ISBN tracking, availability status, and copy management
- **Author and Publisher Database**: Maintain detailed records of authors and publishers
- **Loan Management System**: Track book loans, due dates, and returns
- **Reservation System**: Allow members to reserve books
- **Fine Calculation**: Automatically calculate fines for overdue books
- **Advanced Query Capabilities**: Pre-built views for common reporting needs

## 🗄️ Database Schema

### Tables Structure

#### 1. Members Table
Stores information about library members with validation for age (must be at least 13 years old).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| member_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique member identifier |
| first_name | VARCHAR(50) | NOT NULL | Member's first name |
| last_name | VARCHAR(50) | NOT NULL | Member's last name |
| email | VARCHAR(100) | NOT NULL, UNIQUE | Member's email address |
| phone | VARCHAR(20) | - | Contact phone number |
| address | TEXT | - | Member's physical address |
| date_of_birth | DATE | NOT NULL | Member's birth date |
| membership_date | DATE | NOT NULL, DEFAULT CURRENT_DATE | Date membership began |
| status | ENUM | DEFAULT 'active' | Membership status (active/inactive/suspended) |

#### 2. Books Table
Tracks all books in the library's collection with copy management.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| book_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique book identifier |
| title | VARCHAR(255) | NOT NULL | Book title |
| isbn | VARCHAR(17) | NOT NULL, UNIQUE | International Standard Book Number |
| publication_year | YEAR | - | Year of publication |
| edition | VARCHAR(20) | - | Edition information |
| category | VARCHAR(50) | NOT NULL | Book category/genre |
| total_copies | INT | NOT NULL, DEFAULT 1, CHECK ≥0 | Total copies owned |
| available_copies | INT | NOT NULL, DEFAULT 1, CHECK (0≤x≤total_copies) | Copies currently available |
| publisher_id | INT | FOREIGN KEY | Reference to publisher |

#### 3. Loans Table
Manages book borrowing and return operations with automatic status tracking.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| loan_id | INT | PRIMARY KEY, AUTO_INCREMENT | Unique loan identifier |
| book_id | INT | NOT NULL, FOREIGN KEY | Borrowed book reference |
| member_id | INT | NOT NULL, FOREIGN KEY | Borrower reference |
| loan_date | DATE | NOT NULL, DEFAULT CURRENT_DATE | Date book was borrowed |
| due_date | DATE | NOT NULL | Expected return date |
| return_date | DATE | - | Actual return date |
| status | ENUM | DEFAULT 'active' | Loan status (active/returned/overdue) |

### Key Relationships

- **One-to-Many**: One department can have many employees
- **Many-to-Many**: Employees can work on multiple projects, and projects can have multiple employees
- **One-to-One**: Each employee has exactly one benefits record

### Advanced Features

1. **Automatic Copy Management**: Triggers automatically update available book copies when loans are created or returned
2. **Data Validation**: Check constraints ensure data integrity (e.g., due dates after loan dates)
3. **Performance Optimization**: Indexes on frequently searched columns improve query performance
4. **Pre-built Views**: Simplified queries for common reporting needs

## 🚀 Installation & Setup

### Prerequisites
- MySQL Server 5.7 or higher
- MySQL Workbench (optional, for visual management)

### Step-by-Step Setup

1. **Create the Database**:
   ```sql
   CREATE DATABASE library_management;
   USE library_management;
   ```

2. **Execute the SQL Script**:
   - Run the complete SQL script provided in `library_management.sql`
   - This will create all tables, relationships, and sample data

3. **Verify Installation**:
   ```sql
   SHOW TABLES;
   SELECT COUNT(*) FROM books;
   SELECT COUNT(*) FROM members;
   ```

## 📊 Sample Data

The database includes sample data to help you get started:

- 3 publishers (Penguin Random House, HarperCollins, Simon & Schuster)
- 3 authors (George Orwell, J.K. Rowling, Stephen King)
- 4 books across different genres
- Pre-established relationships between books and authors

## 🔍 Example Queries

### Find Available Books
```sql
SELECT * FROM available_books;
```

### View Active Loans
```sql
SELECT * FROM active_loans;
```

### Find Books by Author
```sql
SELECT b.title, CONCAT(a.first_name, ' ', a.last_name) AS author
FROM books b
JOIN book_authors ba ON b.book_id = ba.book_id
JOIN authors a ON ba.author_id = a.author_id
WHERE a.last_name = 'Orwell';
```

### Calculate Overdue Loans
```sql
SELECT 
    m.first_name, 
    m.last_name, 
    b.title, 
    l.due_date,
    DATEDIFF(CURRENT_DATE, l.due_date) AS days_overdue
FROM loans l
JO members m ON l.member_id = m.member_id
JOIN books b ON l.book_id = b.book_id
WHERE l.return_date IS NULL AND l.due_date < CURRENT_DATE;
```

## 🛠️ Maintenance Tips

1. **Regular Backups**: Schedule daily backups of the database
2. **Index Maintenance**: Rebuild indexes monthly for optimal performance
3. **Data Archiving**: Archive old loan records yearly to maintain performance
4. **Constraint Validation**: Periodically check for constraint violations

## 📈 Performance Considerations

- The database includes indexes on frequently searched columns
- Large libraries should consider partitioning the loans table by year
- For very large collections, consider full-text indexing on book titles

## 🔮 Future Enhancements

1. **Digital Resources Tracking**: Add support for e-books and audiobooks
2. **Integration with ISBN APIs**: Automatically populate book details from ISBN
3. **Advanced Reporting**: Add more pre-built reports for library analytics
4. **Multi-branch Support**: Extend to support multiple library locations

## 📋 License

This database schema is released under the MIT License. Feel free to use and modify for your projects.

## 🤝 Contributing

We welcome contributions to enhance this database design. Please ensure any changes maintain backward compatibility and include proper documentation.

## 💡 Support

For questions or issues regarding this database schema, please open an issue in our GitHub repository or contact our support team at database-support@librarymanagement.com.

---

*This database schema was designed following best practices for relational database design and normalization principles.*
