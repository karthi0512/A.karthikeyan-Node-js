import React, { useState } from 'react';
import { Book, Users, Search, Plus, Trash2, Edit, CheckCircle, XCircle, Calendar } from 'lucide-react';

export default function LibraryManagementSystem() {
const [activeTab, setActiveTab] = useState('books');
const [books, setBooks] = useState([{ id: 1, title: 'To Kill a Mockingbird', author: 'Harper Lee', isbn: '978-0061120084', category: 'Fiction', status: 'available', borrower: null, dueDate: null },
{ id: 2, title: '1984', author: 'George Orwell', isbn: '978-0451524935', category: 'Fiction', status: 'borrowed', borrower: 'John Doe', dueDate: '2025-11-05' },
{ id: 3, title: 'The Great Gatsby', author: 'F. Scott Fitzgerald', isbn: '978-0743273565', category: 'Fiction', status: 'available', borrower: null, dueDate: null },
]);
  
  const [members, setMembers] = useState([
{ id: 1, name: 'John Doe', email: 'john@example.com', phone: '555-0101', membershipDate: '2024-01-15', booksCheckedOut: 1 },
{ id: 2, name: 'Jane Smith', email: 'jane@example.com', phone: '555-0102', membershipDate: '2024-03-20', booksCheckedOut: 0 },
]);
  
  const [searchTerm, setSearchTerm] = useState('');
  const [showAddBook, setShowAddBook] = useState(false);
  const [showAddMember, setShowAddMember] = useState(false);
  const [editingBook, setEditingBook] = useState(null);
  const [editingMember, setEditingMember] = useState(null);
  
  const [newBook, setNewBook] = useState({
    title: '', author: '', isbn: '', category: 'Fiction'
  });
  
  const [newMember, setNewMember] = useState({
    name: '', email: '', phone: ''
  });

  // Book Operations
  const addBook = () => {
    if (newBook.title && newBook.author && newBook.isbn) {
      setBooks([...books, { id: books.length + 1,...newBook,status: 'available', borrower: null, dueDate: null}]);
      setNewBook({ title: '', author: '', isbn: '', category: 'Fiction' });
      setShowAddBook(false);
    }
  };

  const deleteBook = (id) => {
    setBooks(books.filter(book => book.id !== id));
  };

  const updateBook = () => {
    setBooks(books.map(book => book.id === editingBook.id ? editingBook : book));
    setEditingBook(null);
  };

  const borrowBook = (bookId, memberName) => {
    const dueDate = new Date();
    dueDate.setDate(dueDate.getDate() + 14);
    
    setBooks(books.map(book => 
      book.id === bookId 
        ? { ...book, status: 'borrowed', borrower: memberName, dueDate: dueDate.toISOString().split('T')[0] }
        : book
    ));
    
    setMembers(members.map(member =>
      member.name === memberName
        ? { ...member, booksCheckedOut: member.booksCheckedOut + 1 }
        : member
    ));
  };

  const returnBook = (bookId) => {
    const book = books.find(b => b.id === bookId);
    if (book && book.borrower) {
      setMembers(members.map(member =>
        member.name === book.borrower
          ? { ...member, booksCheckedOut: member.booksCheckedOut - 1 }
          : member
      ));
    }
    
    setBooks(books.map(book =>
      book.id === bookId
        ? { ...book, status: 'available', borrower: null, dueDate: null }
        : book
    ));
  };

  // Member Operations
  const addMember = () => {
    if (newMember.name && newMember.email) {
      setMembers([...members, {
        id: members.length + 1,
        ...newMember,
        membershipDate: new Date().toISOString().split('T')[0],
        booksCheckedOut: 0
      }]);
      setNewMember({ name: '', email: '', phone: '' });
      setShowAddMember(false);
    }
  };

  const deleteMember = (id) => {
    setMembers(members.filter(member => member.id !== id));
  };

  const updateMember = () => {
    setMembers(members.map(member => member.id === editingMember.id ? editingMember : member));
    setEditingMember(null);
  };

  // Filter based on search
  const filteredBooks = books.filter(book =>
    book.title.toLowerCase().includes(searchTerm.toLowerCase()) ||
    book.author.toLowerCase().includes(searchTerm.toLowerCase()) ||
    book.isbn.includes(searchTerm)
  );

  const filteredMembers = members.filter(member =>
    member.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    member.email.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-6">
      <div className="max-w-7xl mx-auto">
        {/* Header */}
        <div className="bg-white rounded-lg shadow-lg p-6 mb-6">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-3">
              <Book className="w-10 h-10 text-indigo-600" />
              <div>
                <h1 className="text-3xl font-bold text-gray-800">Library Management System</h1>
                <p className="text-gray-600">Manage books and members efficiently</p>
              </div>
            </div>
            <div className="flex gap-2">
              <div className="bg-indigo-100 px-4 py-2 rounded-lg">
                <p className="text-sm text-gray-600">Total Books</p>
                <p className="text-2xl font-bold text-indigo-600">{books.length}</p>
              </div>
              <div className="bg-green-100 px-4 py-2 rounded-lg">
                <p className="text-sm text-gray-600">Available</p>
                <p className="text-2xl font-bold text-green-600">
                  {books.filter(b => b.status === 'available').length}
                </p>
              </div>
              <div className="bg-orange-100 px-4 py-2 rounded-lg">
                <p className="text-sm text-gray-600">Members</p>
                <p className="text-2xl font-bold text-orange-600">{members.length}</p>
              </div>
            </div>
          </div>
        </div>

        {/* Tabs */}
        <div className="bg-white rounded-lg shadow-lg mb-6">
          <div className="flex border-b">
            <button
              onClick={() => setActiveTab('books')}
              className={`flex items-center gap-2 px-6 py-4 font-semibold ${
                activeTab === 'books'
                  ? 'text-indigo-600 border-b-2 border-indigo-600'
                  : 'text-gray-600 hover:text-indigo-600'
              }`}
            >
              <Book className="w-5 h-5" />
              Books
            </button>
            <button
              onClick={() => setActiveTab('members')}
              className={`flex items-center gap-2 px-6 py-4 font-semibold ${
                activeTab === 'members'
                  ? 'text-indigo-600 border-b-2 border-indigo-600'
                  : 'text-gray-600 hover:text-indigo-600'
              }`}
            >
              <Users className="w-5 h-5" />
              Members
            </button>
          </div>

          {/* Search Bar */}
          <div className="p-6 border-b">
            <div className="flex gap-4">
              <div className="flex-1 relative">
                <Search className="w-5 h-5 absolute left-3 top-3 text-gray-400" />
                <input
                  type="text"
                  placeholder={`Search ${activeTab}...`}
                  value={searchTerm}
                  onChange={(e) => setSearchTerm(e.target.value)}
                  className="w-full pl-10 pr-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
                />
              </div>
              {activeTab === 'books' && (
                <button
                  onClick={() => setShowAddBook(true)}
                  className="flex items-center gap-2 bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700"
                >
                  <Plus className="w-5 h-5" />
                  Add Book
                </button>
              )}
              {activeTab === 'members' && (
                <button
                  onClick={() => setShowAddMember(true)}
                  className="flex items-center gap-2 bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700"
                >
                  <Plus className="w-5 h-5" />
                  Add Member
                </button>
              )}
            </div>
          </div>

          {/* Content Area */}
          <div className="p-6">
            {activeTab === 'books' && (
              <div className="space-y-4">
                {filteredBooks.map(book => (
                  <div key={book.id} className="bg-gray-50 rounded-lg p-4 border border-gray-200">
                    <div className="flex justify-between items-start">
                      <div className="flex-1">
                        <h3 className="text-lg font-semibold text-gray-800">{book.title}</h3>
                        <p className="text-gray-600">by {book.author}</p>
                        <div className="flex gap-4 mt-2 text-sm text-gray-600">
                          <span>ISBN: {book.isbn}</span>
                          <span>Category: {book.category}</span>
                        </div>
                        {book.status === 'borrowed' && (
                          <div className="mt-2 text-sm">
                            <p className="text-orange-600">Borrowed by: {book.borrower}</p>
                            <p className="text-gray-600 flex items-center gap-1">
                              <Calendar className="w-4 h-4" />
                              Due: {book.dueDate}
                            </p>
                          </div>
                        )}
                      </div>
                      <div className="flex flex-col gap-2">
                        <span className={`px-3 py-1 rounded-full text-sm font-semibold ${
                          book.status === 'available'
                            ? 'bg-green-100 text-green-700'
                            : 'bg-orange-100 text-orange-700'
                        }`}>
                          {book.status === 'available' ? (
                            <span className="flex items-center gap-1">
                              <CheckCircle className="w-4 h-4" />
                              Available
                            </span>
                          ) : (
                            <span className="flex items-center gap-1">
                              <XCircle className="w-4 h-4" />
                              Borrowed
                            </span>
                          )}
                        </span>
                        <div className="flex gap-2">
                          {book.status === 'available' ? (
                            <select
                              onChange={(e) => e.target.value && borrowBook(book.id, e.target.value)}
                              className="text-sm border border-gray-300 rounded px-2 py-1"
                            >
                              <option value="">Lend to...</option>
                              {members.map(m => (
                                <option key={m.id} value={m.name}>{m.name}</option>
                              ))}
                            </select>
                          ) : (
                            <button
                              onClick={() => returnBook(book.id)}
                              className="text-sm bg-green-600 text-white px-3 py-1 rounded hover:bg-green-700"
                            >
                              Return
                            </button>
                          )}
                          <button
                            onClick={() => setEditingBook(book)}
                            className="text-indigo-600 hover:text-indigo-800"
                          >
                            <Edit className="w-4 h-4" />
                          </button>
                          <button
                            onClick={() => deleteBook(book.id)}
                            className="text-red-600 hover:text-red-800"
                          >
                            <Trash2 className="w-4 h-4" />
                          </button>
                        </div>
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            )}

            {activeTab === 'members' && (
              <div className="space-y-4">
                {filteredMembers.map(member => (
                  <div key={member.id} className="bg-gray-50 rounded-lg p-4 border border-gray-200">
                    <div className="flex justify-between items-start">
                      <div className="flex-1">
                        <h3 className="text-lg font-semibold text-gray-800">{member.name}</h3>
                        <p className="text-gray-600">{member.email}</p>
                        <div className="flex gap-4 mt-2 text-sm text-gray-600">
                          <span>Phone: {member.phone}</span>
                          <span>Member since: {member.membershipDate}</span>
                          <span className="font-semibold text-indigo-600">
                            Books checked out: {member.booksCheckedOut}
                          </span>
                        </div>
                      </div>
                      <div className="flex gap-2">
                        <button
                          onClick={() => setEditingMember(member)}
                          className="text-indigo-600 hover:text-indigo-800"
                        >
                          <Edit className="w-4 h-4" />
                        </button>
                        <button
                          onClick={() => deleteMember(member.id)}
                          className="text-red-600 hover:text-red-800"
                        >
                          <Trash2 className="w-4 h-4" />
                        </button>
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </div>
        </div>

        {/* Add Book Modal */}
        {showAddBook && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
            <div className="bg-white rounded-lg p-6 w-full max-w-md">
              <h2 className="text-2xl font-bold mb-4">Add New Book</h2>
              <div className="space-y-4">
                <input
                  type="text"
                  placeholder="Title"
                  value={newBook.title}
                  onChange={(e) => setNewBook({...newBook, title: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="text"
                  placeholder="Author"
                  value={newBook.author}
                  onChange={(e) => setNewBook({...newBook, author: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="text"
                  placeholder="ISBN"
                  value={newBook.isbn}
                  onChange={(e) => setNewBook({...newBook, isbn: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <select
                  value={newBook.category}
                  onChange={(e) => setNewBook({...newBook, category: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                >
                  <option>Fiction</option>
                  <option>Non-Fiction</option>
                  <option>Science</option>
                  <option>History</option>
                  <option>Biography</option>
                </select>
                <div className="flex gap-2">
                  <button
                    onClick={addBook}
                    className="flex-1 bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700"
                  >
                    Add Book
                  </button>
                  <button
                    onClick={() => setShowAddBook(false)}
                    className="flex-1 bg-gray-300 text-gray-700 px-4 py-2 rounded-lg hover:bg-gray-400"
                  >
                    Cancel
                  </button>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* Edit Book Modal */}
        {editingBook && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
            <div className="bg-white rounded-lg p-6 w-full max-w-md">
              <h2 className="text-2xl font-bold mb-4">Edit Book</h2>
              <div className="space-y-4">
                <input
                  type="text"
                  value={editingBook.title}
                  onChange={(e) => setEditingBook({...editingBook, title: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="text"
                  value={editingBook.author}
                  onChange={(e) => setEditingBook({...editingBook, author: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="text"
                  value={editingBook.isbn}
                  onChange={(e) => setEditingBook({...editingBook, isbn: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <select
                  value={editingBook.category}
                  onChange={(e) => setEditingBook({...editingBook, category: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                >
                  <option>Fiction</option>
                  <option>Non-Fiction</option>
                  <option>Science</option>
                  <option>History</option>
                  <option>Biography</option>
                </select>
                <div className="flex gap-2">
                  <button
                    onClick={updateBook}
                    className="flex-1 bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700"
                  >
                    Update
                  </button>
                  <button
                    onClick={() => setEditingBook(null)}
                    className="flex-1 bg-gray-300 text-gray-700 px-4 py-2 rounded-lg hover:bg-gray-400"
                  >
                    Cancel
                  </button>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* Add Member Modal */}
        {showAddMember && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
            <div className="bg-white rounded-lg p-6 w-full max-w-md">
              <h2 className="text-2xl font-bold mb-4">Add New Member</h2>
              <div className="space-y-4">
                <input
                  type="text"
                  placeholder="Name"
                  value={newMember.name}
                  onChange={(e) => setNewMember({...newMember, name: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="email"
                  placeholder="Email"
                  value={newMember.email}
                  onChange={(e) => setNewMember({...newMember, email: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="tel"
                  placeholder="Phone"
                  value={newMember.phone}
                  onChange={(e) => setNewMember({...newMember, phone: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <div className="flex gap-2">
                  <button
                    onClick={addMember}
                    className="flex-1 bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700"
                  >
                    Add Member
                  </button>
                  <button
                    onClick={() => setShowAddMember(false)}
                    className="flex-1 bg-gray-300 text-gray-700 px-4 py-2 rounded-lg hover:bg-gray-400"
                  >
                    Cancel
                  </button>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* Edit Member Modal */}
        {editingMember && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
            <div className="bg-white rounded-lg p-6 w-full max-w-md">
              <h2 className="text-2xl font-bold mb-4">Edit Member</h2>
              <div className="space-y-4">
                <input
                  type="text"
                  value={editingMember.name}
                  onChange={(e) => setEditingMember({...editingMember, name: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="email"
                  value={editingMember.email}
                  onChange={(e) => setEditingMember({...editingMember, email: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <input
                  type="tel"
                  value={editingMember.phone}
                  onChange={(e) => setEditingMember({...editingMember, phone: e.target.value})}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg"
                />
                <div className="flex gap-2">
                  <button
                    onClick={updateMember}
                    className="flex-1 bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700"
                  >
                    Update
                  </button>
                  <button
                    onClick={() => setEditingMember(null)}
                    className="flex-1 bg-gray-300 text-gray-700 px-4 py-2 rounded-lg hover:bg-gray-400"
                  >
                    Cancel
                  </button>
                </div>
              </div>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
