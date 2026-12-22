# library-manage-mentsystem
Any online libriry management system that simplyfiy books management essue returing and tracking book
stakeholder Admin:
              student
              library
# user-Stories
us-1 As a student,I want to search books so that I can find study material easyily
us-2 As a student, I want to register an account so that I can access library services.
us-3 As a librarian, I want to manage book issues and returns so that I can maintain borrowing record 
us-4 As a librarian, I want to check book availability so that I can assist students	
us-5 As a Admin, I want to add, update,and delete books so that I can manage the library collection
us-6 As a Admin, I want to manage student and librarian accounts so that I can control system access.

# Accpetance criterial
 us 1 student
 Given The student is loggedin
 When student  search for book
 Then matcing Book should be displayed 

 us 2 student 
 Given: The student is logged in and the book is available
 When: the student request requests to borrow a book
 Then: the book should be issued successfully.

 us-3: Librarian
 Given: The librarian is logged in.
 When: The librarian process a boo issue or return.
 Then: The book records should be update successfuly

 us-4: Librarian
 Given: The librarian is logged in
 When: The librarian searches for a book
 Then: The book availability status should be displyed.

 us-5 Admin
 Given: The admin is logged in
 When: The admin add, updates, or deletes a book
 Then: The book details should be update in thesystem

 us-6 Admin
 Given: The admin is logged in
 when: The admin add, updates, or remove a user accont
 Then: The yser information should be updated successfully





















