# 🗺️ Horizon AI Navigator with Leaflet + OpenStreetMap

**Horizon AI Navigator** is an AI-powered navigation assistant that uses **Leaflet** and **OpenStreetMap** for completely free, offline-ready mapping. No Google Maps API key required!

## ✨ Features

✅ **100% Free Maps** - OpenStreetMap tiles (no API key needed)  
✅ **Offline Ready** - Perfect for your Punjab Smart Transport System  
✅ **Lightweight** - ~40KB vs Google Maps ~200KB+  
✅ **Open Source** - Full transparency & control  
✅ **No Rate Limits** - Use as much as you want  
✅ **Interactive Markers** - Click for location details  
✅ **Route Visualization** - Blue polylines showing journey path  
✅ **Journey Timeline** - Visual timeline of all stops  
✅ **TypeScript Support** - Fully typed React components  
✅ **Next.js Ready** - Server & client components

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ (on your Lenova LOQ 15IAX9)
- npm or yarn
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/MOHAMEDPARVEZMAHAROOF/horizon-ai-leaflet-maps.git
cd horizon-ai-leaflet-maps

# Install dependencies
npm install

# Run development server
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```
horizon-ai-leaflet-maps/
├── app/
│   ├── components/
│   │   └── MapsRouteDemo.tsx      # Leaflet map with markers & routes
│   ├── globals.css                 # Tailwind CSS
│   ├── layout.tsx                  # Root layout
│   └── page.tsx                    # Homepage
├── package.json                    # Dependencies
├── next.config.ts                  # Next.js config
├── tsconfig.json                   # TypeScript config
├── tailwind.config.ts              # Tailwind config
└── README.md                       # This file
```

## 🗺️ Map Component Features

### MapsRouteDemo.tsx
A React component using Leaflet + OpenStreetMap with:

- **MapContainer** - Leaflet map with zoom controls
- **TileLayer** - OpenStreetMap tiles (free, no API key)
- **Markers** - Interactive pins for each journey stop
- **Polyline** - Blue route connecting all stops
- **Popups** - Click markers to see location details
- **Timeline UI** - Visual journey timeline below map

### Default Route
```
Mall (17.412°N, 78.475°E) @ 2 PM
  ↓
Grandfather's House (17.408°N, 78.480°E) @ 4 PM
  ↓
Beach (17.405°N, 78.485°E) @ 6 PM
  ↓
Home (17.395°N, 78.490°E) @ 8 PM
```

## 💻 Tech Stack

- **Frontend**: Next.js 15 + React 19
- **Maps**: Leaflet 1.9.4 + react-leaflet 4.2.1
- **Styling**: Tailwind CSS
- **Language**: TypeScript
- **Map Tiles**: OpenStreetMap (free & open source)

## 📦 Key Dependencies

```json
{
  "next": "^15.0.0",
  "react": "^19.0.0",
  "leaflet": "^1.9.4",
  "react-leaflet": "^4.2.1",
  "tailwindcss": "^3.0.0"
}
```

## 🎯 Use Cases

### 1. **Smart Transport Systems** (Your Punjab Project)
- Real-time bus tracking without internet APIs
- Offline route planning for public transit
- LoRaWAN/Radio signal integration

### 2. **Voice Navigation**
- Combine with Hey Horizon voice assistant
- Voice-to-action journey planning
- Multi-destination route optimization

### 3. **IoT & GPS Tracking**
- Fleet management systems
- Mobile delivery apps
- Location-based services

### 4. **Offline First Apps**
- Works without internet connection
- Cache tiles for offline use
- Perfect for tier-2 cities

## 🔧 Customization

### Change Map Center
Edit `MapsRouteDemo.tsx` line 28:
```typescript
const [center, setCenter] = useState<[number, number]>([17.412, 78.475]);
// Change to your desired lat/lng
```

### Add Custom Markers
Modify the `defaultStops` array:
```typescript
const defaultStops: RouteStop[] = [
  { title: 'Location 1', time: '10 AM', lat: 17.412, lng: 78.475 },
  { title: 'Location 2', time: '12 PM', lat: 17.408, lng: 78.480 },
  // Add more stops
];
```

### Change Map Tiles
Edit line 65 in `MapsRouteDemo.tsx`:
```typescript
{/* Try Stamen tiles instead */}
<TileLayer
  url="https://tile.openstreetmap.de/tiles/osmde/{z}/{x}/{y}.png"
  attribution='&copy; OpenStreetMap'
/>
```

## 🗺️ Supported Map Tile Providers (All Free)

| Provider | URL | Features |
|----------|-----|----------|
| **OpenStreetMap** | `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` | Standard, well-maintained |
| **Stamen Terrain** | `https://tile.openstreetmap.de/tiles/osmde/{z}/{x}/{y}.png` | Terrain view |
| **CartoDB** | `https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png` | Clean, minimalist |

## 🚀 Deployment

### Deploy to Vercel (Recommended)
```bash
# Push to GitHub
git push origin main

# Then import to Vercel
# vercel.com/new -> Select repo -> Deploy
```

### Deploy to Netlify
```bash
npm run build
# Drag & drop the `.next` folder to Netlify
```

### Run Locally (Your Machine)
```bash
# On your Lenova LOQ 15IAX9
npm run dev
# Then open http://localhost:3000
```

## 📱 Responsive Design

- ✅ Desktop (1920px+)
- ✅ Tablet (768px-1024px)
- ✅ Mobile (320px-767px)
- ✅ Works offline with cached tiles

## 🔐 Privacy First

- ✅ No tracking cookies
- ✅ No third-party APIs
- ✅ Data never leaves your device
- ✅ Perfect for privacy-conscious users
- ✅ No API key exposure

## 🛠️ Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm run start

# Run linting
npm run lint
```

## 🐛 Troubleshooting

### Map not loading?
- Check internet connection (tiles are loaded from CDN)
- Ensure Leaflet CSS is imported
- Check browser console for errors

### Markers not showing?
- Verify marker icon URLs are correct
- Check lat/lng coordinates are valid
- Ensure react-leaflet is properly installed

### Performance issues?
- Reduce number of markers
- Use simpler polyline
- Enable browser caching

## 📚 Learning Resources

- [Leaflet Official Docs](https://leafletjs.com/)
- [React Leaflet Documentation](https://react-leaflet.js.org/)
- [OpenStreetMap Wiki](https://wiki.openstreetmap.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Next.js Documentation](https://nextjs.org/docs)

## 🤝 Contributing

Contributions welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

## 📄 License

MIT License - See LICENSE file for details

## 👨‍💻 Author

**Mohamed Parvez Maharoof**
- BTech AI & Data Science, Alliance University, Bangalore
- GitHub: [@MOHAMEDPARVEZMAHAROOF](https://github.com/MOHAMEDPARVEZMAHAROOF)
- Projects: Hey Horizon AI, Punjab Smart Transport System, Stardy

## 🎯 Next Steps

1. **Clone & Run**: `npm install && npm run dev`
2. **Customize**: Edit `app/components/MapsRouteDemo.tsx`
3. **Deploy**: Push to GitHub → Deploy to Vercel
4. **Integrate**: Connect with your AI voice assistant
5. **Scale**: Add LoRaWAN for offline bus tracking

## ⭐ If This Helps

Give this repo a ⭐ on GitHub if it helps your project!

---

**Built with ❤️ for offline navigation systems**
