<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PlasticTrade India</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Load Phosphor Icons -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    <style>
        /* Use Inter font */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6; /* Light gray background */
        }
        /* Style for the active tab */
        .tab-btn.active {
            background-color: #10B981; /* Emerald 500 */
            color: white;
            font-weight: 600;
        }
        /* Simple transition for tab buttons */
        .tab-btn {
            transition: all 0.2s ease-in-out;
        }
    </style>
</head>
<body class="text-gray-900">

    <div class="container max-w-6xl mx-auto p-4 md:p-8">
        
        <!-- Header -->
        <header class="text-center mb-8">
            <h1 class="text-4xl font-bold text-emerald-600 flex items-center justify-center gap-3">
                <i class="ph-bold ph-recycle"></i>
                PlasticTrade India
            </h1>
            <p class="text-lg text-gray-600 mt-2">Connecting sellers of plastic scrap with buyers.</p>
        </header>

        <!-- Tab Controls -->
        <div class="flex justify-center space-x-4 mb-8">
            <button id="show-listings-btn" class="tab-btn active text-lg py-3 px-6 rounded-lg shadow-md">
                <i class="ph ph-shopping-bag-open"></i> Browse Listings
            </button>
            <button id="show-form-btn" class="tab-btn bg-white text-gray-700 text-lg py-3 px-6 rounded-lg shadow-md hover:bg-gray-50">
                <i class="ph ph-tag"></i> Sell Your Plastic
            </button>
        </div>

        <!-- Main Content -->
        <main>
            <!-- Section 1: Sell Plastic Form (Hidden by default) -->
            <section id="sell-form-section" class="hidden">
                <div class="max-w-lg mx-auto bg-white p-6 md:p-8 rounded-2xl shadow-xl border border-gray-200">
                    <h2 class="text-2xl font-bold text-center mb-6 text-gray-800">Create a New Listing</h2>
                    <form id="sell-form" class="space-y-5">
                        
                        <div>
                            <label for="plastic-type" class="block text-sm font-medium text-gray-700 mb-1">Type of Plastic</label>
                            <select id="plastic-type" name="plastic-type" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                                <option value="PET">PET (Bottles, Jars)</option>
                                <option value="HDPE">HDPE (Jugs, Crates)</option>
                                <option value="LDPE">LDPE (Bags, Films)</option>
                                <option value="PP">PP (Tubs, Caps, Furniture)</option>
                                <option value="PS">PS (Styrofoam, Cutlery)</option>
                                <option value="Mixed">Mixed / Other</option>
                            </select>
                        </div>

                        <div>
                            <label for="description" class="block text-sm font-medium text-gray-700 mb-1">Description</label>
                            <input type="text" id="description" name="description" placeholder="e.g., '1 large bag of milk jugs'" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                        </div>

                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <label for="weight" class="block text-sm font-medium text-gray-700 mb-1">Approx. Weight (kg)</label>
                                <input type="number" id="weight" name="weight" step="0.5" min="0.5" placeholder="e.g., 5.5" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                            </div>
                            <div>
                                <label for="price" class="block text-sm font-medium text-gray-700 mb-1">Asking Price (₹)</label>
                                <input type="number" id="price" name="price" min="0" placeholder="e.g., 150" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                            </div>
                        </div>

                        <div>
                            <label for="location" class="block text-sm font-medium text-gray-700 mb-1">Your City / Location</label>
                            <input type="text" id="location" name="location" placeholder="e.g., 'Jaipur, Rajasthan'" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                        </div>

                        <div>
                            <label for="phone" class="block text-sm font-medium text-gray-700 mb-1">Phone Number</label>
                            <input type="tel" id="phone" name="phone" pattern="[0-9]{10}" title="Please enter a 10-digit Indian phone number" placeholder="10-digit mobile number" required class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                        </div>

                        <button type="submit" id="submit-btn" class="w-full bg-emerald-600 text-white font-bold py-3 px-6 rounded-lg text-lg hover:bg-emerald-700 transition-colors duration-200 flex items-center justify-center gap-2">
                            <span id="submit-btn-text">Submit Listing</span>
                            <div id="submit-loader" class="hidden w-5 h-5 border-2 border-white border-t-transparent rounded-full animate-spin"></div>
                        </button>
                    </form>
                </div>
            </section>

            <!-- Section 2: Browse Listings (Visible by default) -->
            <section id="listings-section">
                <div id="listings-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Listings will be dynamically inserted here -->
                </div>
                
                <div id="loading-spinner" class="text-center py-10">
                    <div class="w-10 h-10 border-4 border-emerald-500 border-t-transparent rounded-full animate-spin mx-auto"></div>
                    <p class="mt-3 text-gray-600">Loading listings...</p>
                </div>
                
                <div id="no-listings-message" class="hidden text-center py-10 px-6 bg-white rounded-lg shadow-md">
                     <i class="ph-light ph-wind text-6xl text-gray-400"></i>
                    <h3 class="text-2xl font-semibold text-gray-700 mt-4">No listings yet.</h3>
                    <p class="text-gray-500 mt-2">Be the first to sell your plastic!</p>
                </div>
            </section>
        </main>
    </div>

    <!-- Modal for Success/Error Messages -->
    <div id="message-modal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 hidden" role="alertdialog" aria-modal="true">
        <div classs="bg-white max-w-sm w-full p-6 rounded-xl shadow-2xl text-center">
            <div id="modal-icon" class="mx-auto flex items-center justify-center h-12 w-12 rounded-full bg-green-100">
                 <!-- Icon will be set by JS -->
            </div>
            <h3 id="modal-title" class="text-xl font-bold mt-4 text-gray-900"></h3>
            <p id="modal-message" class="text-md text-gray-600 mt-2"></p>
            <button id="modal-close-btn" class="mt-6 w-full bg-emerald-600 text-white py-2 px-4 rounded-lg font-medium hover:bg-emerald-700 transition-colors">
                Got it
            </button>
        </div>
    </div>


    <!-- Firebase and App Logic -->
    <script type="module">
        // Firebase 11.6.1 SDKs
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { 
            getAuth, 
            signInAnonymously, 
            signInWithCustomToken, 
            onAuthStateChanged 
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { 
            getFirestore, 
            collection, 
            addDoc, 
            onSnapshot, 
            doc, 
            deleteDoc, 
            serverTimestamp,
            setLogLevel
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // --- GLOBAL VARIABLES ---
        let db, auth, currentUserId;
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');

        // --- UI ELEMENTS ---
        const showListingsBtn = document.getElementById('show-listings-btn');
        const showFormBtn = document.getElementById('show-form-btn');
        const listingsSection = document.getElementById('listings-section');
        const sellFormSection = document.getElementById('sell-form-section');
        const sellForm = document.getElementById('sell-form');
        const listingsGrid = document.getElementById('listings-grid');
        const loadingSpinner = document.getElementById('loading-spinner');
        const noListingsMessage = document.getElementById('no-listings-message');
        
        // Modal elements
        const messageModal = document.getElementById('message-modal');
        const modalIcon = document.getElementById('modal-icon');
        const modalTitle = document.getElementById('modal-title');
        const modalMessage = document.getElementById('modal-message');
        const modalCloseBtn = document.getElementById('modal-close-btn');

        // Submit button elements
        const submitBtn = document.getElementById('submit-btn');
        const submitBtnText = document.getElementById('submit-btn-text');
        const submitLoader = document.getElementById('submit-loader');

        // --- TAB NAVIGATION ---
        function showSection(sectionToShow) {
            if (sectionToShow === 'listings') {
                listingsSection.classList.remove('hidden');
                sellFormSection.classList.add('hidden');
                showListingsBtn.classList.add('active');
                showFormBtn.classList.remove('active');
            } else {
                listingsSection.classList.add('hidden');
                sellFormSection.classList.remove('hidden');
                showListingsBtn.classList.remove('active');
                showFormBtn.classList.add('active');
            }
        }
        
        showListingsBtn.addEventListener('click', () => showSection('listings'));
        showFormBtn.addEventListener('click', () => showSection('form'));
        
        // --- MODAL FUNCTIONS ---
        function showModal(type, title, message) {
            if (type === 'success') {
                modalIcon.innerHTML = `<i class="ph ph-check-circle text-4xl text-green-600"></i>`;
                modalIcon.className = "mx-auto flex items-center justify-center h-12 w-12 rounded-full bg-green-100";
                modalCloseBtn.className = "mt-6 w-full bg-emerald-600 text-white py-2 px-4 rounded-lg font-medium hover:bg-emerald-700 transition-colors";
            } else { // error
                modalIcon.innerHTML = `<i class="ph ph-x-circle text-4xl text-red-600"></i>`;
                modalIcon.className = "mx-auto flex items-center justify-center h-12 w-12 rounded-full bg-red-100";
                modalCloseBtn.className = "mt-6 w-full bg-red-600 text-white py-2 px-4 rounded-lg font-medium hover:bg-red-700 transition-colors";
            }
            modalTitle.textContent = title;
            modalMessage.textContent = message;
            messageModal.classList.remove('hidden');
        }
        
        modalCloseBtn.addEventListener('click', () => {
            messageModal.classList.add('hidden');
        });

        // --- APP INITIALIZATION ---
        async function initialize() {
            try {
                // Initialize Firebase
                const app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);
                setLogLevel('Debug');

                // Handle Authentication
                onAuthStateChanged(auth, async (user) => {
                    if (user) {
                        currentUserId = user.uid;
                        console.log("User authenticated:", currentUserId);
                        // Once authenticated, subscribe to listings
                        subscribeToListings();
                    }
                });

                if (auth.currentUser) {
                    currentUserId = auth.currentUser.uid;
                    console.log("Already signed in:", currentUserId);
                    subscribeToListings();
                } else if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
            } catch (error) {
                console.error("Firebase initialization error:", error);
                showModal('error', 'Connection Error', 'Could not connect to the database. Please refresh the page.');
                loadingSpinner.classList.add('hidden');
            }
        }

        // --- FIRESTORE: SUBSCRIBE TO LISTINGS ---
        function subscribeToListings() {
            const listingsCollectionRef = collection(db, `artifacts/${appId}/public/data/plastic_listings`);
            
            onSnapshot(listingsCollectionRef, (snapshot) => {
                loadingSpinner.classList.add('hidden');
                
                if (snapshot.empty) {
                    noListingsMessage.classList.remove('hidden');
                    listingsGrid.innerHTML = '';
                    return;
                }
                
                noListingsMessage.classList.add('hidden');
                
                // Sort docs in JavaScript (newest first)
                const docs = snapshot.docs;
                docs.sort((a, b) => {
                    const timeA = a.data().createdAt?.toMillis() || 0;
                    const timeB = b.data().createdAt?.toMillis() || 0;
                    return timeB - timeA;
                });
                
                renderListings(docs);
                
            }, (error) => {
                console.error("Error fetching listings:", error);
                showModal('error', 'Fetch Error', 'Could not load listings. Please check your connection.');
                loadingSpinner.classList.add('hidden');
            });
        }

        // --- RENDER LISTINGS ---
        function renderListings(docs) {
            listingsGrid.innerHTML = ''; // Clear existing listings
            
            docs.forEach(doc => {
                const listing = doc.data();
                const docId = doc.id;

                const card = document.createElement('div');
                card.className = 'bg-white shadow-lg rounded-xl p-5 border border-gray-200 flex flex-col transition-shadow hover:shadow-xl';
                
                // Format data
                const price = `₹${Number(listing.price).toLocaleString('en-IN')}`;
                const weight = `${Number(listing.weight_kg).toLocaleString('en-IN')} kg`;
                const phoneLink = `tel:${listing.phone}`;
                const timestamp = listing.createdAt?.toDate().toLocaleString('en-IN', { day: 'numeric', month: 'short', year: 'numeric' }) || 'Just now';

                let deleteButtonHtml = '';
                // Show delete button only if the listing was created by the current user
                if (listing.userId === currentUserId) {
                    deleteButtonHtml = `
                        <button data-id="${docId}" class="delete-btn absolute top-3 right-3 text-gray-400 hover:text-red-500 transition-colors">
                            <i class="ph-bold ph-trash text-xl"></i>
                        </button>
                    `;
                }

                card.innerHTML = `
                    <div class="relative">
                        <span class="inline-block bg-emerald-100 text-emerald-800 text-xs font-semibold px-3 py-1 rounded-full mb-2">
                            ${listing.type}
                        </span>
                        ${deleteButtonHtml}
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 mb-1">${listing.description}</h3>
                    <p class="text-sm text-gray-500 mb-4">${listing.location}</p>

                    <div class="flex-grow"></div> <!-- Pushes content down -->

                    <div class="space-y-2 mb-4">
                        <div class="flex justify-between items-center">
                            <span class="text-gray-600 font-medium">Price:</span>
                            <span class="text-xl font-bold text-emerald-600">${price}</span>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-gray-600 font-medium">Weight:</span>
                            <span class="text-lg font-semibold text-gray-800">${weight}</span>
                        </div>
                         <div class="flex justify-between items-center pt-2">
                            <span class="text-gray-600 font-medium flex items-center gap-1"><i class="ph ph-phone"></i>Contact:</span>
                            <span class="text-lg font-semibold text-gray-800">${listing.phone}</span>
                        </div>
                    </div>
                    
                    <a href="${phoneLink}" class="block w-full text-center bg-blue-600 text-white font-bold py-3 px-4 rounded-lg hover:bg-blue-700 transition-colors duration-200 flex items-center justify-center gap-2">
                        <i class="ph-bold ph-phone-call"></i>
                        Call Seller Now
                    </a>
                    <p class="text-center text-xs text-gray-400 mt-3">Posted: ${timestamp}</p>
                `;
                
                listingsGrid.appendChild(card);
            });
        }

        // --- FORM SUBMISSION ---
        sellForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!currentUserId || !db) {
                showModal('error', 'Not Ready', 'Please wait a moment and try again.');
                return;
            }

            // Show loading state
            submitBtn.disabled = true;
            submitBtnText.classList.add('hidden');
            submitLoader.classList.remove('hidden');

            const formData = new FormData(sellForm);
            
            const newListing = {
                type: formData.get('plastic-type'),
                description: formData.get('description'),
                weight_kg: parseFloat(formData.get('weight')),
                price: parseInt(formData.get('price'), 10),
                location: formData.get('location'),
                phone: formData.get('phone'),
                userId: currentUserId, // Tag with user ID for deletion
                createdAt: serverTimestamp()
            };

            try {
                const listingsCollectionRef = collection(db, `artifacts/${appId}/public/data/plastic_listings`);
                await addDoc(listingsCollectionRef, newListing);
                
                showModal('success', 'Success!', 'Your listing has been posted.');
                sellForm.reset();
                showSection('listings'); // Switch back to listings view

            } catch (error) {
                console.error("Error adding document: ", error);
                showModal('error', 'Submission Failed', 'Could not post your listing. Please try again.');
            } finally {
                // Hide loading state
                submitBtn.disabled = false;
                submitBtnText.classList.remove('hidden');
                submitLoader.classList.add('hidden');
            }
        });

        // --- DELETE LISTING (Event Delegation) ---
        listingsGrid.addEventListener('click', async (e) => {
            // Find the delete button, even if the icon was clicked
            const deleteButton = e.target.closest('.delete-btn');
            
            if (deleteButton) {
                const docId = deleteButton.dataset.id;
                
                // Use a simple custom confirmation instead of window.confirm
                showModal('error', 'Are you sure?', 'Do you want to delete this listing? This cannot be undone.');
                // We re-purpose the "Got it" button to be a "Delete" button
                modalTitle.textContent = 'Are you sure?';
                modalMessage.textContent = 'Do you want to delete this listing? This cannot be undone.';
                modalCloseBtn.textContent = 'Yes, Delete';
                
                // Create a new event listener for the modal button, just for this action
                const deleteConfirmation = async () => {
                    modalCloseBtn.removeEventListener('click', deleteConfirmation);
                    messageModal.classList.add('hidden');
                    modalCloseBtn.textContent = 'Got it'; // Reset button text
                    
                    try {
                        const docRef = doc(db, `artifacts/${appId}/public/data/plastic_listings`, docId);
                        await deleteDoc(docRef);
                        // No need to re-render, onSnapshot will handle it.
                        console.log("Document deleted!");
                    } catch (error) {
                        console.error("Error deleting document:", error);
                        showModal('error', 'Delete Failed', 'Could not delete the listing.');
                    }
                };
                
                modalCloseBtn.addEventListener('click', deleteConfirmation, { once: true });
                
                // Also handle if they close the modal by clicking outside (if we add that feature)
                // For this simple modal, they must click a button.
            }
        });

        // --- START THE APP ---
        document.addEventListener('DOMContentLoaded', initialize);
    </script>

</body>
</html>
