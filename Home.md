import React, { useState } from 'react';
import { Home, MessageCircle, Users, Bell, Search, Upload, X } from 'lucide-react';

// Localization for Hebrew
const translations = {
  he: {
    appName: 'ATL',
    home: 'בית',
    messages: 'הודעות',
    connections: 'חיבורים',
    notifications: 'התראות',
    searchPlaceholder: 'חפש משתמשים, נושאים...',
    newPost: 'פוסט חדש',
    welcome: 'ברוכים הבאים ל-ATL',
    postPlaceholder: 'מה אתם חושבים?',
    uploadImage: 'העלאת תמונה',
    share: 'שתף',
    cancel: 'בטל'
  }
};

// Main Social Network Component
const ATLSocialNetwork = () => {
  const [language] = useState('he');
  const [activeTab, setActiveTab] = useState('home');
  const [searchQuery, setSearchQuery] = useState('');
  const [isPostModalOpen, setIsPostModalOpen] = useState(false);
  const [postText, setPostText] = useState('');
  const [postImage, setPostImage] = useState(null);
  const [posts, setPosts] = useState([]);

  const t = translations[language];

  const handleImageUpload = (event) => {
    const file = event.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onloadend = () => {
        setPostImage(reader.result);
      };
      reader.readAsDataURL(file);
    }
  };

  const submitPost = () => {
    if (postText.trim() || postImage) {
      const newPost = {
        id: Date.now(),
        text: postText,
        image: postImage,
        timestamp: new Date()
      };
      setPosts([newPost, ...posts]);
      setPostText('');
      setPostImage(null);
      setIsPostModalOpen(false);
    }
  };

  const PostModal = () => (
    <div className="fixed inset-0 bg-green-100 bg-opacity-50 flex items-center justify-center z-50 rtl">
      <div className="bg-white rounded-lg w-11/12 max-w-md p-4 border-2 border-green-500">
        <div className="flex justify-between items-center mb-4">
          <button onClick={() => setIsPostModalOpen(false)} className="text-green-600">
            <X />
          </button>
          <h2 className="text-xl font-bold text-green-700">{t.newPost}</h2>
          <button 
            onClick={submitPost} 
            className="bg-green-500 text-white px-4 py-2 rounded hover:bg-green-600"
          >
            {t.share}
          </button>
        </div>
        <textarea 
          value={postText}
          onChange={(e) => setPostText(e.target.value)}
          placeholder={t.postPlaceholder}
          className="w-full h-32 border-2 border-green-300 rounded p-2 mb-4 focus:ring-2 focus:ring-green-400"
        />
        {postImage && (
          <div className="relative mb-4">
            <img 
              src={postImage} 
              alt="Uploaded" 
              className="w-full h-48 object-cover rounded border-2 border-green-300"
            />
            <button 
              onClick={() => setPostImage(null)}
              className="absolute top-2 right-2 bg-green-500 text-white rounded-full p-1"
            >
              <X size={16} />
            </button>
          </div>
        )}
        <div className="flex justify-between items-center">
          <label className="cursor-pointer flex items-center text-green-600">
            <Upload className="text-green-500" />
            <input 
              type="file" 
              accept="image/*" 
              className="hidden"
              onChange={handleImageUpload}
            />
            <span className="ml-2">{t.uploadImage}</span>
          </label>
        </div>
      </div>
    </div>
  );

  const NavBar = () => (
    <div className="fixed bottom-0 left-0 right-0 bg-white border-t-2 border-green-300 flex justify-around p-3 rtl">
      {[
        { tab: 'home', icon: Home, label: t.home },
        { tab: 'messages', icon: MessageCircle, label: t.messages },
        { tab: 'connections', icon: Users, label: t.connections },
        { tab: 'notifications', icon: Bell, label: t.notifications }
      ].map(({ tab, icon: Icon, label }) => (
        <button 
          key={tab}
          onClick={() => setActiveTab(tab)} 
          className={`flex flex-col items-center ${activeTab === tab ? 'text-green-600' : 'text-gray-500'}`}
        >
          <Icon />
          <span className="text-xs">{label}</span>
        </button>
      ))}
    </div>
  );

  const SearchBar = () => (
    <div className="sticky top-0 bg-white p-3 shadow-sm rtl border-b-2 border-green-300">
      <div className="relative">
        <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-green-400" />
        <input 
          type="text" 
          value={searchQuery}
          onChange={(e) => setSearchQuery(e.target.value)}
          placeholder={t.searchPlaceholder}
          className="w-full pl-10 pr-3 py-2 border-2 border-green-300 rounded-full focus:outline-none focus:ring-2 focus:ring-green-500"
        />
      </div>
    </div>
  );

  const HomeContent = () => (
    <div className="p-4 rtl">
      <h1 className="text-2xl font-bold mb-4 text-green-700">{t.welcome}</h1>
      <button 
        onClick={() => setIsPostModalOpen(true)}
        className="w-full bg-green-500 text-white py-2 rounded-lg mb-4 hover:bg-green-600"
      >
        {t.newPost}
      </button>
      
      {/* Posts Feed */}
      <div>
        {posts.map(post => (
          <div key={post.id} className="bg-white p-4 rounded-lg shadow-md mb-4 border-2 border-green-300">
            {post.text && <p className="mb-2 text-green-800">{post.text}</p>}
            {post.image && (
              <img 
                src={post.image} 
                alt="Post" 
                className="w-full h-64 object-cover rounded-lg mb-2 border-2 border-green-200"
              />
            )}
            <span className="text-sm text-green-600">
              {post.timestamp.toLocaleString('he-IL')}
            </span>
          </div>
        ))}
      </div>
    </div>
  );

  return (
    <div className="max-w-md mx-auto min-h-screen bg-green-50 flex flex-col">
      <SearchBar />
      
      {/* Main Content Area */}
      <div className="flex-grow overflow-y-auto pb-16">
        {activeTab === 'home' && <HomeContent />}
        {/* Other tab contents would be similar */}
      </div>
      
      <NavBar />
      
      {/* Post Modal */}
      {isPostModalOpen && <PostModal />}
    </div>
  );
};

export default ATLSocialNetwork;
