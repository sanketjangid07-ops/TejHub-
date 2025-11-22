import React, { useState, useEffect, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import { 
 getAuth, 
 signInAnonymously, 
 onAuthStateChanged, 
 signInWithCustomToken 
} from 'firebase/auth';
import { 
 getFirestore, 
 collection, 
 addDoc, 
 query, 
 onSnapshot, 
 orderBy, 
 deleteDoc, 
 doc, 
 serverTimestamp 
} from 'firebase/firestore';
import { 
 Car, 
 Plus, 
 FileText, 
 Share2, 
 Trash2, 
 PieChart, 
 Users, 
 Wallet, 
 LogOut, 
 Upload,
 CheckCircle,
 Menu,
 X
} from 'lucide-react';

// --- FIREBASE CONFIGURATION & SETUP ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

// --- UTILITY FUNCTIONS ---
const formatCurrency = (amount) => {
 return new Intl.NumberFormat('en-IN', {
   style: 'currency',
   currency: 'INR',
   maximumFractionDigits: 0
 }).format(amount);
};

const formatDate = (timestamp) => {
 if (!timestamp) return '';
 return new Date(timestamp.seconds * 1000).toLocaleDateString('en-IN', {
   day: 'numeric', month: 'short', year: 'numeric'
 });
};

// --- COMPONENTS ---

// 1. LOGIN SCREEN
const LoginScreen = ({ onLogin }) => (
 <div className="min-h-screen bg-slate-900 flex items-center justify-center p-4">
   <div className="bg-slate-800 p-8 rounded-2xl shadow-2xl w-full max-w-sm border border-slate-700 text-center">
     <div className="w-20 h-20 bg-amber-500 rounded-full mx-auto mb-6 flex items-center justify-center shadow-lg shadow-amber-500/20">
       <Car size={40} className="text-slate-900" />
     </div>
     <h1 className="text-3xl font-bold text-white mb-2 tracking-wide">TejHub</h1>
     <p className="text-slate-400 mb-8">Premium Fleet Management</p>
     
     <div className="space-y-4">
       <button 
         onClick={() => onLogin('Partner 1')}
         className="w-full bg-slate-700 hover:bg-slate-600 text-white py-3 rounded-xl font-medium transition-all border border-slate-600 flex items-center justify-center gap-2"
       >
         <Users size={18} /> Partner 1 Login
       </button>
       <button 
         onClick={() => onLogin('Partner 2')}
         className="w-full bg-slate-700 hover:bg-slate-600 text-white py-3 rounded-xl font-medium transition-all border border-slate-600 flex items-center justify-center gap-2"
       >
         <Users size={18} /> Partner 2 Login
       </button>
       <button 
         onClick={() => onLogin('Partner 3')}
         className="w-full bg-amber-500 hover:bg-amber-600 text-slate-900 py-3 rounded-xl font-bold transition-all shadow-lg shadow-amber-500/20 flex items-center justify-center gap-2"
       >
         <Users size={18} /> Admin / Manager
       </button>
     </div>
     <p className="mt-8 text-xs text-slate-500">Secure Cloud Environment v1.0</p>
   </div>
 </div>
);

// 2. INVOICE PREVIEW MODAL (Printable)
const InvoiceModal = ({ booking, onClose }) => {
 const printInvoice = () => {
   // Creating a printable area trick
   const printContent = document.getElementById('printable-invoice').innerHTML;
   const originalContent = document.body.innerHTML;
   
   // Simple window print hack for this sandbox environment
   // Ideally we use a library, but this works natively
   const printWindow = window.open('', '', 'height=600,width=800');
   printWindow.document.write('<html><head><title>Invoice</title>');
   printWindow.document.write('<style>body{font-family: sans-serif; padding: 20px;} .header{text-align:center; margin-bottom: 30px;} .row{display:flex; justify-content:space-between; margin-bottom: 10px; border-bottom: 1px solid #eee; padding-bottom: 5px;} .total{font-weight:bold; font-size: 1.2em; border-top: 2px solid #000; padding-top: 10px; margin-top: 20px;} </style>');
   printWindow.document.write('</head><body>');
   printWindow.document.write(printContent);
   printWindow.document.write('</body></html>');
   printWindow.document.close();
   printWindow.print();
 };

 const shareWhatsApp = () => {
   const text = `*TejHub Invoice*\n\nHello ${booking.customerName},\nHere is your trip detail:\n🚗 Route: ${booking.pickup} to ${booking.drop}\n📅 Date: ${booking.date}\n💰 Total Amount: ₹${booking.amount}\n\nThank you for choosing TejHub!`;
   window.open(`https://wa.me/?text=${encodeURIComponent(text)}`, '_blank');
 };

 return (
   <div className="fixed inset-0 bg-black/80 z-50 flex items-center justify-center p-4 backdrop-blur-sm">
     <div className="bg-white w-full max-w-md rounded-xl overflow-hidden shadow-2xl animate-in fade-in zoom-in duration-200">
       
       {/* Printable Area */}
       <div id="printable-invoice" className="p-8 bg-white text-slate-900">
         <div className="text-center border-b-2 border-amber-500 pb-6 mb-6">
           <h1 className="text-4xl font-bold text-slate-900 tracking-tighter">TejHub</h1>
           <p className="text-sm text-slate-500 tracking-widest uppercase mt-1">Premium Travel Partner</p>
         </div>

         <div className="space-y-4 text-sm">
           <div className="flex justify-between">
             <span className="text-slate-500">Bill To:</span>
             <span className="font-bold">{booking.customerName}</span>
           </div>
           <div className="flex justify-between">
             <span className="text-slate-500">Date:</span>
             <span>{booking.date}</span>
           </div>
            <div className="flex justify-between">
             <span className="text-slate-500">Vehicle:</span>
             <span className="uppercase">{booking.carModel || 'Sedan Premium'}</span>
           </div>
           
           <div className="mt-8 mb-4 border-t border-slate-200"></div>

           <div className="flex justify-between font-medium">
             <span>Trip Route</span>
             <span>{booking.pickup} ➔ {booking.drop}</span>
           </div>

           <div className="mt-8 border-t-2 border-slate-900 pt-4 flex justify-between items-center">
             <span className="text-lg font-bold">Total</span>
             <span className="text-2xl font-bold text-amber-600">₹{booking.amount}</span>
           </div>
           
           <div className="mt-12 text-center text-xs text-slate-400">
             <p>Thank you for riding with TejHub.</p>
             <p>Contact: +91 98765 43210</p>
           </div>
         </div>
       </div>

       {/* Action Buttons */}
       <div className="bg-slate-50 p-4 border-t flex gap-3">
         <button onClick={onClose} className="flex-1 py-3 text-slate-600 font-medium">Close</button>
         <button onClick={shareWhatsApp} className="flex-1 bg-green-500 text-white py-3 rounded-lg font-medium flex items-center justify-center gap-2 hover:bg-green-600">
           <Share2 size={18} /> WhatsApp
         </button>
         <button onClick={printInvoice} className="flex-1 bg-slate-900 text-white py-3 rounded-lg font-medium flex items-center justify-center gap-2 hover:bg-slate-800">
            PDF/Print
         </button>
       </div>
     </div>
   </div>
 );
};

// 3. MAIN APP COMPONENT
export default function TejHubApp() {
 const [user, setUser] = useState(null);
 const [activeTab, setActiveTab] = useState('dashboard');
 const [currentUserLabel, setCurrentUserLabel] = useState('');
 
 // Data States
 const [bookings, setBookings] = useState([]);
 const [expenses, setExpenses] = useState([]);
 const [loading, setLoading] = useState(true);

 // Form States
 const [showBookingForm, setShowBookingForm] = useState(false);
 const [showExpenseForm, setShowExpenseForm] = useState(false);
 const [selectedBooking, setSelectedBooking] = useState(null); // For Invoice

 // Input States
 const [newBooking, setNewBooking] = useState({ customerName: '', pickup: '', drop: '', amount: '', date: '', carModel: 'Dzire' });
 const [newExpense, setNewExpense] = useState({ title: '', amount: '', category: 'Fuel', date: '' });

 // --- AUTH INITIALIZATION ---
 useEffect(() => {
   const initAuth = async () => {
     if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
       await signInWithCustomToken(auth, __initial_auth_token);
     } else {
       await signInAnonymously(auth);
     }
   };
   initAuth();
   const unsubscribe = onAuthStateChanged(auth, (u) => {
     setUser(u);
     if (!u) setCurrentUserLabel('');
   });
   return () => unsubscribe();
 }, []);

 // --- DATA SYNCING ---
 useEffect(() => {
   if (!user) return;
   
   // We use a PUBLIC collection for shared data between partners
   // path: /artifacts/{appId}/public/data/{collection}
   const bookingsRef = collection(db, 'artifacts', appId, 'public', 'data', 'bookings');
   const expensesRef = collection(db, 'artifacts', appId, 'public', 'data', 'expenses');

   // Load Bookings
   const unsubBookings = onSnapshot(query(bookingsRef, orderBy('createdAt', 'desc')), (snapshot) => {
     const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
     setBookings(data);
     setLoading(false);
   }, (err) => console.error(err));

   // Load Expenses
   const unsubExpenses = onSnapshot(query(expensesRef, orderBy('createdAt', 'desc')), (snapshot) => {
     const data = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
     setExpenses(data);
   }, (err) => console.error(err));

   return () => {
     unsubBookings();
     unsubExpenses();
   };
 }, [user]);

 // --- HANDLERS ---
 const handleLogin = (label) => {
   setCurrentUserLabel(label); // Just UI state for now, auth is already anonymous
 };

 const handleAddBooking = async (e) => {
   e.preventDefault();
   if (!newBooking.amount || !newBooking.customerName) return;
   try {
     await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'bookings'), {
       ...newBooking,
       amount: parseFloat(newBooking.amount),
       createdAt: serverTimestamp(),
       createdBy: currentUserLabel
     });
     setShowBookingForm(false);
     setNewBooking({ customerName: '', pickup: '', drop: '', amount: '', date: '', carModel: 'Dzire' });
   } catch (error) {
     console.error("Error adding booking:", error);
   }
 };

 const handleAddExpense = async (e) => {
   e.preventDefault();
   if (!newExpense.amount || !newExpense.title) return;
   try {
     await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'expenses'), {
       ...newExpense,
       amount: parseFloat(newExpense.amount),
       createdAt: serverTimestamp(),
       createdBy: currentUserLabel
     });
     setShowExpenseForm(false);
     setNewExpense({ title: '', amount: '', category: 'Fuel', date: '' });
   } catch (error) {
     console.error("Error adding expense:", error);
   }
 };

 const deleteItem = async (collectionName, id) => {
   if (confirm('Are you sure you want to delete this?')) {
     await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', collectionName, id));
   }
 };

 // --- CALCULATIONS ---
 const totalRevenue = bookings.reduce((sum, b) => sum + (b.amount || 0), 0);
 const totalExpenses = expenses.reduce((sum, e) => sum + (e.amount || 0), 0);
 const netProfit = totalRevenue - totalExpenses;
 const partnerShare = netProfit / 3;

 if (!currentUserLabel) {
   return <LoginScreen onLogin={handleLogin} />;
 }

 // --- RENDER VIEWS ---
 const renderDashboard = () => (
   <div className="space-y-6 animate-in slide-in-from-bottom-4 duration-500">
     {/* Header Stats */}
     <div className="grid grid-cols-2 gap-4">
       <div className="bg-slate-800 p-5 rounded-2xl shadow-lg border border-slate-700">
         <p className="text-slate-400 text-xs uppercase tracking-wider mb-1">Total Revenue</p>
         <p className="text-2xl font-bold text-green-400">{formatCurrency(totalRevenue)}</p>
       </div>
       <div className="bg-slate-800 p-5 rounded-2xl shadow-lg border border-slate-700">
         <p className="text-slate-400 text-xs uppercase tracking-wider mb-1">Expenses</p>
         <p className="text-2xl font-bold text-red-400">{formatCurrency(totalExpenses)}</p>
       </div>
     </div>

     {/* Main Profit Card */}
     <div className="bg-gradient-to-br from-amber-500 to-amber-600 p-6 rounded-3xl shadow-xl shadow-amber-500/20 text-slate-900 relative overflow-hidden">
       <div className="absolute top-0 right-0 p-4 opacity-20">
         <PieChart size={100} />
       </div>
       <p className="text-slate-800 font-medium mb-1 opacity-80">Net Profit (Cloud Synced)</p>
       <h2 className="text-4xl font-bold tracking-tight mb-4">{formatCurrency(netProfit)}</h2>
       <div className="bg-white/20 backdrop-blur-md rounded-xl p-3 flex items-center justify-between">
         <span className="text-sm font-semibold">Per Partner Share</span>
         <span className="text-xl font-bold">{formatCurrency(partnerShare)}</span>
       </div>
     </div>

     {/* Recent Activity Mini List */}
     <div className="bg-slate-800 rounded-2xl p-5 border border-slate-700">
       <h3 className="text-white font-semibold mb-4 flex items-center gap-2">
         <CheckCircle size={16} className="text-amber-500" /> Recent Bookings
       </h3>
       <div className="space-y-3">
         {bookings.slice(0, 3).map(b => (
           <div key={b.id} className="flex justify-between items-center text-sm border-b border-slate-700 pb-2 last:border-0">
             <div>
               <p className="text-slate-200 font-medium">{b.customerName}</p>
               <p className="text-slate-500 text-xs">{b.pickup} to {b.drop}</p>
             </div>
             <span className="text-green-400 font-medium">+{b.amount}</span>
           </div>
         ))}
         {bookings.length === 0 && <p className="text-slate-500 text-sm">No bookings yet.</p>}
       </div>
     </div>
   </div>
 );

 const renderBookings = () => (
   <div className="space-y-4 pb-20">
     <div className="flex justify-between items-center mb-2">
       <h2 className="text-2xl font-bold text-white">Bookings</h2>
       <button 
         onClick={() => setShowBookingForm(true)}
         className="bg-amber-500 text-slate-900 px-4 py-2 rounded-lg font-bold flex items-center gap-2 shadow-lg hover:bg-amber-400 transition-colors"
       >
         <Plus size={18} /> Add Trip
       </button>
     </div>

     {bookings.map((b) => (
       <div key={b.id} className="bg-slate-800 rounded-xl p-4 border-l-4 border-amber-500 shadow-md">
         <div className="flex justify-between items-start mb-2">
           <div>
             <h3 className="text-lg font-bold text-white">{b.customerName}</h3>
             <p className="text-xs text-slate-400">{b.date} • <span className="text-amber-500">{b.carModel}</span></p>
           </div>
           <div className="text-right">
             <p className="text-xl font-bold text-green-400">₹{b.amount}</p>
             <button 
               onClick={() => deleteItem('bookings', b.id)}
               className="text-slate-600 hover:text-red-400 p-1 mt-1"
             >
               <Trash2 size={16} />
             </button>
           </div>
         </div>
         <div className="bg-slate-900/50 rounded-lg p-2 mb-3">
           <div className="flex items-center gap-2 text-sm text-slate-300">
             <div className="w-2 h-2 bg-green-500 rounded-full"></div>
             {b.pickup}
           </div>
           <div className="ml-1 border-l border-dashed border-slate-600 h-3 my-1"></div>
           <div className="flex items-center gap-2 text-sm text-slate-300">
             <div className="w-2 h-2 bg-red-500 rounded-full"></div>
             {b.drop}
           </div>
         </div>
         <div className="flex gap-2">
           <button 
             onClick={() => setSelectedBooking(b)}
             className="flex-1 bg-slate-700 hover:bg-slate-600 text-white py-2 rounded-lg text-sm font-medium flex items-center justify-center gap-2 transition-colors"
           >
             <FileText size={16} /> Invoice / Share
           </button>
         </div>
       </div>
     ))}
     {bookings.length === 0 && (
       <div className="text-center py-20 text-slate-500">
         <Car size={48} className="mx-auto mb-4 opacity-20" />
         <p>No trips added yet.</p>
       </div>
     )}
   </div>
 );

 const renderExpenses = () => (
   <div className="space-y-4 pb-20">
     <div className="flex justify-between items-center mb-2">
       <h2 className="text-2xl font-bold text-white">Expenses</h2>
       <button 
         onClick={() => setShowExpenseForm(true)}
         className="bg-red-500 text-white px-4 py-2 rounded-lg font-bold flex items-center gap-2 shadow-lg hover:bg-red-600 transition-colors"
       >
         <Plus size={18} /> Add Bill
       </button>
     </div>

     <div className="grid grid-cols-2 gap-3 mb-4">
       {/* Expense Summary Cards */}
       <div className="bg-slate-800 p-3 rounded-xl border border-slate-700">
           <span className="text-xs text-slate-400 block">Fuel</span>
           <span className="font-bold text-white text-lg">
               {formatCurrency(expenses.filter(e => e.category === 'Fuel').reduce((acc, curr) => acc + curr.amount, 0))}
           </span>
       </div>
       <div className="bg-slate-800 p-3 rounded-xl border border-slate-700">
           <span className="text-xs text-slate-400 block">Maintenance</span>
           <span className="font-bold text-white text-lg">
                {formatCurrency(expenses.filter(e => e.category === 'Maintenance').reduce((acc, curr) => acc + curr.amount, 0))}
           </span>
       </div>
     </div>

     {expenses.map((e) => (
       <div key={e.id} className="bg-slate-800 rounded-xl p-4 flex justify-between items-center shadow-sm">
         <div className="flex items-center gap-4">
           <div className={`p-3 rounded-full ${e.category === 'Fuel' ? 'bg-orange-500/20 text-orange-500' : 'bg-blue-500/20 text-blue-500'}`}>
               {e.category === 'Fuel' ? <Wallet size={20}/> : <Car size={20}/>}
           </div>
           <div>
             <h3 className="font-bold text-white">{e.title}</h3>
             <p className="text-xs text-slate-400">{e.date} • {e.category}</p>
             {/* Simulated Photo attachment badge */}
             <div className="flex items-center gap-1 mt-1 text-xs text-blue-400">
                <FileText size={10} /> Bill Photo (Demo)
             </div>
           </div>
         </div>
         <div className="text-right">
           <p className="text-lg font-bold text-white">-₹{e.amount}</p>
           <button 
             onClick={() => deleteItem('expenses', e.id)}
             className="text-slate-600 hover:text-red-400 text-xs mt-1"
           >
             Remove
           </button>
         </div>
       </div>
     ))}
   </div>
 );

 const renderPartners = () => (
     <div className="space-y-6 pb-20 animate-in fade-in duration-500">
       <h2 className="text-2xl font-bold text-white">Partner Settlement</h2>
       
       <div className="bg-slate-800 rounded-2xl overflow-hidden border border-slate-700">
           <div className="bg-slate-900/50 p-4 border-b border-slate-700 text-center">
               <span className="text-slate-400 text-sm">Total Distributable Profit</span>
               <h3 className="text-3xl font-bold text-green-400 mt-1">{formatCurrency(netProfit)}</h3>
           </div>
           
           <div className="p-4 space-y-4">
               {[1, 2, 3].map(num => (
                   <div key={num} className="flex justify-between items-center p-3 bg-slate-700/30 rounded-xl">
                       <div className="flex items-center gap-3">
                           <div className="w-10 h-10 bg-slate-600 rounded-full flex items-center justify-center text-white font-bold">
                               P{num}
                           </div>
                           <div>
                               <p className="text-white font-medium">Partner {num}</p>
                               <p className="text-xs text-slate-400">{num === 1 ? 'Admin' : 'Investor'}</p>
                           </div>
                       </div>
                       <div className="text-right">
                           <p className="text-green-400 font-bold">{formatCurrency(partnerShare)}</p>
                           <span className="text-[10px] uppercase bg-green-900 text-green-300 px-2 py-0.5 rounded-full">Settled</span>
                       </div>
                   </div>
               ))}
           </div>
           <div className="p-4 bg-amber-500/10 text-amber-500 text-xs text-center border-t border-slate-700/50">
               Automated settlement updated live via Cloud
           </div>
       </div>

       <button onClick={() => setCurrentUserLabel('')} className="w-full bg-slate-800 text-red-400 py-3 rounded-xl flex items-center justify-center gap-2 mt-8">
           <LogOut size={18} /> Log Out
       </button>
     </div>
 );

 return (
   <div className="bg-slate-950 min-h-screen font-sans text-slate-200">
     <div className="max-w-md mx-auto min-h-screen bg-slate-900 relative shadow-2xl overflow-hidden flex flex-col">
       
       {/* TOP APP BAR */}
       <div className="bg-slate-900/80 backdrop-blur-md p-4 sticky top-0 z-30 flex justify-between items-center border-b border-slate-800">
         <div className="flex items-center gap-2">
           <div className="w-8 h-8 bg-amber-500 rounded-lg flex items-center justify-center shadow-lg shadow-amber-500/20">
              <Car size={18} className="text-slate-900" />
           </div>
           <span className="font-bold text-xl tracking-tight text-white">TejHub</span>
         </div>
         <div className="flex items-center gap-3">
            <span className="text-xs text-slate-400 bg-slate-800 px-2 py-1 rounded-full border border-slate-700">
               {currentUserLabel}
            </span>
         </div>
       </div>

       {/* CONTENT AREA */}
       <div className="flex-1 p-4 overflow-y-auto">
         {activeTab === 'dashboard' && renderDashboard()}
         {activeTab === 'bookings' && renderBookings()}
         {activeTab === 'expenses' && renderExpenses()}
         {activeTab === 'partners' && renderPartners()}
       </div>

       {/* BOTTOM NAVIGATION */}
       <div className="bg-slate-900 border-t border-slate-800 p-2 sticky bottom-0 z-30">
         <div className="flex justify-around items-center">
           <button 
             onClick={() => setActiveTab('dashboard')}
             className={`flex flex-col items-center p-2 rounded-xl transition-all ${activeTab === 'dashboard' ? 'text-amber-500' : 'text-slate-500 hover:text-slate-300'}`}
           >
             <PieChart size={24} strokeWidth={activeTab === 'dashboard' ? 2.5 : 2} />
             <span className="text-[10px] mt-1 font-medium">Home</span>
           </button>
           <button 
             onClick={() => setActiveTab('bookings')}
             className={`flex flex-col items-center p-2 rounded-xl transition-all ${activeTab === 'bookings' ? 'text-amber-500' : 'text-slate-500 hover:text-slate-300'}`}
           >
             <Car size={24} strokeWidth={activeTab === 'bookings' ? 2.5 : 2} />
             <span className="text-[10px] mt-1 font-medium">Trips</span>
           </button>
            <button 
             onClick={() => setActiveTab('expenses')}
             className={`flex flex-col items-center p-2 rounded-xl transition-all ${activeTab === 'expenses' ? 'text-amber-500' : 'text-slate-500 hover:text-slate-300'}`}
           >
             <Wallet size={24} strokeWidth={activeTab === 'expenses' ? 2.5 : 2} />
             <span className="text-[10px] mt-1 font-medium">Bills</span>
           </button>
           <button 
             onClick={() => setActiveTab('partners')}
             className={`flex flex-col items-center p-2 rounded-xl transition-all ${activeTab === 'partners' ? 'text-amber-500' : 'text-slate-500 hover:text-slate-300'}`}
           >
             <Users size={24} strokeWidth={activeTab === 'partners' ? 2.5 : 2} />
             <span className="text-[10px] mt-1 font-medium">Team</span>
           </button>
         </div>
       </div>

       {/* MODALS */}
       {/* Add Booking Modal */}
       {showBookingForm && (
         <div className="fixed inset-0 bg-black/80 z-50 flex items-end sm:items-center justify-center p-4">
           <div className="bg-slate-800 w-full max-w-md rounded-t-2xl sm:rounded-2xl p-6 animate-in slide-in-from-bottom duration-300">
             <div className="flex justify-between items-center mb-6">
               <h3 className="text-xl font-bold text-white">New Trip</h3>
               <button onClick={() => setShowBookingForm(false)} className="text-slate-400"><X size={24}/></button>
             </div>
             <form onSubmit={handleAddBooking} className="space-y-4">
               <input 
                 type="text" placeholder="Customer Name" required 
                 className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-amber-500 outline-none"
                 value={newBooking.customerName} onChange={e => setNewBooking({...newBooking, customerName: e.target.value})}
               />
               <div className="grid grid-cols-2 gap-3">
                   <input 
                   type="date" required 
                   className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-amber-500 outline-none"
                   value={newBooking.date} onChange={e => setNewBooking({...newBooking, date: e.target.value})}
                   />
                   <select 
                       className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-amber-500 outline-none"
                       value={newBooking.carModel} onChange={e => setNewBooking({...newBooking, carModel: e.target.value})}
                   >
                       <option>Dzire</option>
                       <option>Innova</option>
                       <option>Ertiga</option>
                       <option>Tempo</option>
                   </select>
               </div>
               <input 
                 type="text" placeholder="Pickup Location" required 
                 className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-amber-500 outline-none"
                 value={newBooking.pickup} onChange={e => setNewBooking({...newBooking, pickup: e.target.value})}
               />
               <input 
                 type="text" placeholder="Drop Location" required 
                 className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-amber-500 outline-none"
                 value={newBooking.drop} onChange={e => setNewBooking({...newBooking, drop: e.target.value})}
               />
               <div className="relative">
                 <span className="absolute left-3 top-3 text-slate-500">₹</span>
                 <input 
                   type="number" placeholder="Amount" required 
                   className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 pl-8 text-white focus:border-amber-500 outline-none"
                   value={newBooking.amount} onChange={e => setNewBooking({...newBooking, amount: e.target.value})}
                 />
               </div>
               <button type="submit" className="w-full bg-amber-500 hover:bg-amber-600 text-slate-900 font-bold py-3 rounded-xl mt-2 transition-colors">
                 Save Trip
               </button>
             </form>
           </div>
         </div>
       )}

       {/* Add Expense Modal */}
       {showExpenseForm && (
         <div className="fixed inset-0 bg-black/80 z-50 flex items-end sm:items-center justify-center p-4">
            <div className="bg-slate-800 w-full max-w-md rounded-t-2xl sm:rounded-2xl p-6 animate-in slide-in-from-bottom duration-300">
             <div className="flex justify-between items-center mb-6">
               <h3 className="text-xl font-bold text-white">Add Expense</h3>
               <button onClick={() => setShowExpenseForm(false)} className="text-slate-400"><X size={24}/></button>
             </div>
             <form onSubmit={handleAddExpense} className="space-y-4">
               <select 
                   className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-red-500 outline-none"
                   value={newExpense.category} onChange={e => setNewExpense({...newExpense, category: e.target.value})}
               >
                   <option>Fuel</option>
                   <option>Maintenance</option>
                   <option>Driver Salary</option>
                   <option>Toll/Parking</option>
                   <option>Office</option>
               </select>
               <input 
                 type="text" placeholder="Description (e.g. Petrol Full)" required 
                 className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-red-500 outline-none"
                 value={newExpense.title} onChange={e => setNewExpense({...newExpense, title: e.target.value})}
               />
               <input 
                 type="date" required 
                 className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 text-white focus:border-red-500 outline-none"
                 value={newExpense.date} onChange={e => setNewExpense({...newExpense, date: e.target.value})}
               />
               <div className="relative">
                 <span className="absolute left-3 top-3 text-slate-500">₹</span>
                 <input 
                   type="number" placeholder="Cost" required 
                   className="w-full bg-slate-900 border border-slate-700 rounded-xl p-3 pl-8 text-white focus:border-red-500 outline-none"
                   value={newExpense.amount} onChange={e => setNewExpense({...newExpense, amount: e.target.value})}
                 />
               </div>
               
               {/* Simulated Photo Upload UI */}
               <div className="border-2 border-dashed border-slate-600 rounded-xl p-4 flex flex-col items-center justify-center text-slate-400 gap-2 cursor-pointer hover:border-slate-500 hover:bg-slate-700/50 transition-colors">
                   <Upload size={24} />
                   <span className="text-xs">Tap to upload Bill Photo (Demo)</span>
               </div>

               <button type="submit" className="w-full bg-red-500 hover:bg-red-600 text-white font-bold py-3 rounded-xl mt-2 transition-colors">
                 Add Expense
               </button>
             </form>
           </div>
         </div>
       )}

       {/* Invoice Preview Modal */}
       {selectedBooking && (
         <InvoiceModal 
           booking={selectedBooking} 
           onClose={() => setSelectedBooking(null)} 
         />
       )}

     </div>
   </div>
 );
}
