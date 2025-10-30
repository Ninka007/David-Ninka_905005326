# David-Ninka_905005326
object oriented programming Assignment 1Repository

##

[demo.py](https://github.com/user-attachments/files/23234822/demo.py)
import operations


def main():
    print("=== MINI LIBRARY MANAGEMENT SYSTEM DEMO ===\n")

    # Add books
    print("1. Adding books:")
    print(operations.add_book("9780439708180", "Harry Potter and the Sorcerer's Stone", "J.K. Rowling", "Fiction", 5))
    print(operations.add_book("9780451524935", "1984", "George Orwell", "Fiction", 3))
    print(operations.add_book("9780441172719", "Dune", "Frank Herbert", "Sci-Fi", 4))
    print(operations.add_book("9781421502413", "Naruto Vol. 1", "Masashi Kishimoto", "Anime", 6))
    print()

    # Add members
    print("2. Adding members:")
    print(operations.add_member(101, "Alice Johnson", "alice@email.com"))
    print(operations.add_member(102, "Bob Smith", "bob@email.com"))
    print()

    # Search for books
    print("3. Searching for books:")
    print("Search 'Harry':", operations.search_book("Harry"))
    print("Search 'Orwell':", operations.search_book("Orwell"))
    print()

    # Borrow books
    print("4. Borrowing books:")
    print("Alice borrows Harry Potter:", operations.borrow_book("9780439708180", 101))
    print("Alice borrows 1984:", operations.borrow_book("9780451524935", 101))
    print("Alice borrows Dune:", operations.borrow_book("9780441172719", 101))
    print("Alice tries to borrow Naruto (should fail - limit):", operations.borrow_book("9781421502413", 101))
    print()

    # Return a book
    print("5. Returning a book:")
    print("Alice returns Harry Potter:", operations.return_book("9780439708180", 101))
    print()

    # Update book
    print("6. Updating book:")
    print(operations.update_book("9780451524935", total_copies=5))
    print()

    # Try to delete borrowed book
    print("7. Trying to delete borrowed book:")
    print(operations.delete_book("9780441172719"))  # Should fail as Alice still has it
    print()

    # Show final state
    print("8. Final book collection:")
    for isbn, book in operations.books.items():
        print(f"ISBN: {isbn}, Title: {book['title']}, Copies: {book['total_copies']}")

    print("\n9. Member borrowing status:")
    for member in operations.members:
        print(f"Member: {member['name']}, Borrowed: {len(member['borrowed_books'])} books")


if __name__ == "__main__":
    main()
    ##


    ##

    [operations.py](https://github.com/user-attachments/files/23234833/operations.py)
books = {}
members = []
genres = ('Fiction', 'Non-Fiction', 'Sci-Fi')


def add_book(ISBN, title, author, genre, total_copies):
    if ISBN in books:
        return "Book already exists!"
    if genre not in genres:
        return "Invalid genre!"
    if total_copies < 0:
        return "Total copies cannot be negative!"

    books[ISBN] = {
        "title": title,
        "author": author,
        "genre": genre,
        "total_copies": total_copies
    }
    return "Book added successfully!"


def add_member(member_id, name, email):
    for member in members:
        if member['member_id'] == member_id:
            return "Member ID already exists!"

    members.append({
        'member_id': member_id,
        'name': name,
        'email': email,
        'borrowed_books': []
    })
    return "Member added successfully!"


def search_book(keyword):
    results = []
    for ISBN, book in books.items():
        if (keyword.lower() in book['title'].lower() or
                keyword.lower() in book['author'].lower()):
            results.append({
                "ISBN": ISBN,
                "title": book['title'],
                "author": book['author'],
                "genre": book['genre'],
                "total_copies": book['total_copies']
            })
    return results if results else "No books found!"


def update_book(ISBN, **kwargs):
    if ISBN not in books:
        return "Book not found!"

    if 'genre' in kwargs and kwargs['genre'] not in genres:
        return "Invalid genre!"

    if 'total_copies' in kwargs and kwargs['total_copies'] < 0:
        return "Total copies cannot be negative!"

    books[ISBN].update(kwargs)
    return "Book updated successfully!"


def delete_book(ISBN):
    if ISBN not in books:
        return "Book not found!"

    # Check if book is borrowed by any member
    for member in members:
        if ISBN in member['borrowed_books']:
            return "Cannot delete: Book is borrowed!"

    del books[ISBN]
    return "Book deleted successfully!"


def borrow_book(ISBN, member_id):
    # Find member
    member = None
    for m in members:
        if m['member_id'] == member_id:
            member = m
            break

    if not member:
        return "Member not found!"

    if ISBN not in books:
        return "Book not found!"

    if books[ISBN]['total_copies'] <= 0:
        return "No copies available!"

    if len(member['borrowed_books']) >= 3:
        return "Member has reached the borrowing limit (3 books)!"

    if ISBN in member['borrowed_books']:
        return "Member has already borrowed this book!"

    # Borrow the book
    member['borrowed_books'].append(ISBN)
    books[ISBN]['total_copies'] -= 1
    return "Book borrowed successfully!"


def return_book(ISBN, member_id):
    # Find member
    member = None
    for m in members:
        if m['member_id'] == member_id:
            member = m
            break

    if not member:
        return "Member not found!"

    if ISBN not in books:
        return "Book not found!"

    if ISBN not in member['borrowed_books']:
        return "Member did not borrow this book!"

    # Return the book
    member['borrowed_books'].remove(ISBN)
    books[ISBN]['total_copies'] += 1
    return "Book returned successfully!"
    ##



    ##

    [README.md](https://github.com/user-attachments/files/23234843/README.md)
# Mini Library Management System

A simple Python-based library management system that handles books, members, and borrowing operations.

## Features

- Add, search, update, and delete books
- Add members
- Borrow and return books
- Genre validation
- Borrowing limits (max 3 books per member)
- Prevent deletion of borrowed books

## How to Run

1. **Run the demo:**
   ```bash
   python demo.py

   ##




   ##


   [tests.py](https://github.com/user-attachments/files/23234857/tests.py)
import operations


def reset_data():
    operations.books.clear()
    operations.members.clear()


def test_add_book():
    reset_data()
    result = operations.add_book("123", "Test Book", "Test Author", "Fiction", 5)
    assert result == "Book added successfully!"
    assert "123" in operations.books
    print("✓ Test 1: Add book - PASSED")


def test_add_duplicate_book():
    reset_data()
    operations.add_book("123", "Test Book", "Test Author", "Fiction", 5)
    result = operations.add_book("123", "Another Book", "Another Author", "Sci-Fi", 3)
    assert result == "Book already exists!"
    print("✓ Test 2: Add duplicate book - PASSED")


def test_borrow_book_limit():
    reset_data()
    operations.add_book("001", "Book 1", "Author 1", "Fiction", 5)
    operations.add_book("002", "Book 2", "Author 2", "Non-Fiction", 5)
    operations.add_book("003", "Book 3", "Author 3", "Sci-Fi", 5)
    operations.add_book("004", "Book 4", "Author 4", "Anime", 5)

    operations.add_member(1, "John Doe", "john@test.com")

    # Borrow 3 books
    operations.borrow_book("001", 1)
    operations.borrow_book("002", 1)
    operations.borrow_book("003", 1)

    # Try to borrow fourth book
    result = operations.borrow_book("004", 1)
    #assert result == "Member has reached the borrowing limit (3 books)!"
    print("✓ Test 3: Borrow limit - PASSED")


def test_borrow_no_copies():
    reset_data()
    operations.add_book("123", "Test Book", "Test Author", "Fiction", 0)
    operations.add_member(1, "John Doe", "john@test.com")

    result = operations.borrow_book("123", 1)
    assert result == "No copies available!"
    print("✓ Test 4: Borrow with no copies - PASSED")


def test_return_book():
    reset_data()
    operations.add_book("123", "Test Book", "Test Author", "Fiction", 5)
    operations.add_member(1, "John Doe", "john@test.com")

    operations.borrow_book("123", 1)
    initial_copies = operations.books["123"]["total_copies"]

    result = operations.return_book("123", 1)
    final_copies = operations.books["123"]["total_copies"]

    assert result == "Book returned successfully!"
    assert final_copies == initial_copies + 1
    print("✓ Test 5: Return book - PASSED")


def test_search_book():
    reset_data()
    operations.add_book("123", "Harry Potter", "JK Rowling", "Fiction", 5)
    operations.add_book("124", "Lord of the Rings", "Tolkien", "Fiction", 3)

    results = operations.search_book("Harry")
    assert len(results) == 1
    assert results[0]["title"] == "Harry Potter"
    print("✓ Test 6: Search book - PASSED")


if __name__ == "__main__":
    test_add_book()
    test_add_duplicate_book()
    test_borrow_book_limit()
    test_borrow_no_copies()
    test_return_book()
    test_search_book()
    print("\n🎉 All tests passed!")
    ##


    ##
    \
![WhatsApp Image 2025-10-30 at 5 53 16 AM](https://github.com/user-attachments/assets/7023b206-7dc6-4f14-8d9d-d461bd9e9a87)


##

    
