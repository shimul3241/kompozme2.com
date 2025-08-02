# kompozme2.com
import Header from "@/components/Header";
import Sidebar from "@/components/Sidebar";
import VideoCard from "@/components/VideoCard";

const Index = () => {
  // Sample video data
  const videos = [
    {
      title: "Building a Modern React Application with TypeScript",
      thumbnail: "https://images.unsplash.com/photo-1633356122544-f134324a6cee?w=400&h=225&fit=crop",
      channelName: "Code Academy",
      channelAvatar: "https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=32&h=32&fit=crop&crop=face",
      views: "1.2M views",
      timestamp: "2 days ago",
      duration: "15:32"
    },
    {
      title: "10 Amazing JavaScript Tips You Didn't Know",
      thumbnail: "https://images.unsplash.com/photo-1627398242454-45a1465c2479?w=400&h=225&fit=crop",
      channelName: "Web Dev Pro",
      channelAvatar: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=32&h=32&fit=crop&crop=face",
      views: "856K views",
      timestamp: "1 week ago",
      duration: "12:45"
    },
    {
      title: "CSS Grid vs Flexbox - Complete Guide",
      thumbnail: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?w=400&h=225&fit=crop",
      channelName: "Design Masters",
      channelAvatar: "https://images.unsplash.com/photo-1494790108755-2616b612c79c?w=32&h=32&fit=crop&crop=face",
      views: "432K views",
      timestamp: "3 days ago",
      duration: "18:20"
    },
    {
      title: "Node.js Best Practices for Production",
      thumbnail: "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=400&h=225&fit=crop",
      channelName: "Backend Guru",
      channelAvatar: "https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=32&h=32&fit=crop&crop=face",
      views: "723K views",
      timestamp: "5 days ago",
      duration: "22:10"
    },
    {
      title: "React Performance Optimization Techniques",
      thumbnail: "https://images.unsplash.com/photo-1581287053822-fd7bf4f4bfec?w=400&h=225&fit=crop",
      channelName: "React Central",
      channelAvatar: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=32&h=32&fit=crop&crop=face",
      views: "1.8M views",
      timestamp: "1 day ago",
      duration: "25:14"
    },
    {
      title: "Database Design Fundamentals",
      thumbnail: "https://images.unsplash.com/photo-1544383835-bda2bc66a55d?w=400&h=225&fit=crop",
      channelName: "Data Science Hub",
      channelAvatar: "https://images.unsplash.com/photo-1494790108755-2616b612c79c?w=32&h=32&fit=crop&crop=face",
      views: "654K views",
      timestamp: "4 days ago",
      duration: "19:33"
    },
    {
      title: "Modern Authentication with JWT",
      thumbnail: "https://images.unsplash.com/photo-1563206767-5b18f218e8de?w=400&h=225&fit=crop",
      channelName: "Security First",
      channelAvatar: "https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=32&h=32&fit=crop&crop=face",
      views: "891K views",
      timestamp: "6 days ago",
      duration: "16:45"
    },
    {
      title: "API Design Best Practices",
      thumbnail: "https://images.unsplash.com/photo-1551434678-e076c223a692?w=400&h=225&fit=crop",
      channelName: "API Masters",
      channelAvatar: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=32&h=32&fit=crop&crop=face",
      views: "567K views",
      timestamp: "1 week ago",
      duration: "21:08"
    }
  ];

  // Duplicate videos to show more content
  const allVideos = [...videos, ...videos, ...videos];

  return (
    <div className="min-h-screen bg-background">
      <Header />
      <Sidebar />
      
      {/* Main Content */}
      <main className="ml-60 pt-16 p-6">
        <div className="max-w-7xl mx-auto">
          {/* Video Grid */}
          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-x-4 gap-y-6">
            {allVideos.map((video, index) => (
              <VideoCard
                key={index}
                title={video.title}
                thumbnail={video.thumbnail}
                channelName={video.channelName}
                channelAvatar={video.channelAvatar}
                views={video.views}
                timestamp={video.timestamp}
                duration={video.duration}
              />
            ))}
          </div>
        </div>
      </main>
    </div>
  );
};

export default Index;
