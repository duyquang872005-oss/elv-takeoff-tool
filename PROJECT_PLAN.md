# ELV Takeoff Tool - Dự Án Bóc Khối Lượng Thiết Bị ELV

## **Mục Tiêu Chung**
Xây dựng công cụ **Web-based (No Backend)** hỗ trợ bóc khối lượng thiết bị ELV từ bản vẽ kỹ thuật bằng Computer Vision + OCR.

**Nguyên tắc quan trọng**: 
- ✅ Chạy 100% trên trình duyệt (Browser)
- ✅ Không cần server backend
- ✅ AI chỉ là hỗ trợ - người dùng phải xác nhận
- ✅ Lưu dữ liệu local trên máy user (IndexedDB)

---

## **Stack Công Nghệ**

### Frontend
- **Next.js 14** (React Framework)
- **TypeScript** (Type safety)
- **TailwindCSS + shadcn/ui** (UI Components)
- **Zustand** (State management)
- **React Canvas** (Canvas rendering)

### Computer Vision & Processing (Chạy trên Browser)
- **OpenCV.js** (Image processing, template matching)
- **Tesseract.js** (OCR - nhận diện X2, X3, X4...)
- **PDF.js** (Đọc PDF trực tiếp trên browser)
- **Canvas API** (Render & annotate)

### Data Storage (Client-side)
- **IndexedDB** (Lưu symbol library, detections, projects)
- **LocalStorage** (Settings, preferences)
- **File API** (Upload/Export files)

### Deployment
- **Vercel** hoặc **GitHub Pages** (Static hosting)
- **Docker** (Optional, cho development)

---

## **Phân Chia Phases**

### **Phase 1: Setup + PDF/Image Upload + Basic Symbol Matching (Days 1-3)**
- Setup Next.js project
- PDF.js integration (chuyển PDF → Image)
- Upload UI
- OpenCV.js template matching
- Display detections on canvas
- Confidence score

### **Phase 2: OCR + Multiplier Detection (Days 4-5)**
- Tesseract.js integration
- Detect X2, X3, X4 text
- Match multiplier to symbols
- Calculate quantity

### **Phase 3: Annotation & Visual Marking (Days 6-7)**
- Bounding box + markers on canvas
- Editable quantity display
- Click to view details
- Drag to reposition

### **Phase 4: Symbol Library Management (Days 8-9)**
- CRUD symbol library
- Upload symbol samples
- Equipment type management
- System classification

### **Phase 5: Review & Confirmation (Days 10-11)**
- Review table (split view)
- Confirm/reject/edit
- Manual add
- Needs Review filter

### **Phase 6: BOQ Aggregation & Export (Days 12-13)**
- Aggregate quantities by equipment
- Summary view
- Export to Excel
- Export to CSV/PDF

### **Phase 7: Project Management (Days 14-15)**
- Multiple drawings per project
- Project save/load
- Revision history
- Multiple pages handling

### **Phase 8: Advanced Features (Days 16+)**
- AI training (YOLO.js)
- Rotation/scale detection
- Legend auto-skip
- Batch processing
- Region selection (polygon)

---

## **Cấu Trúc Thư Mục**

```
elv-takeoff-tool/
├── app/
│   ├── layout.tsx                    # Root layout
│   ├── page.tsx                      # Landing page
│   ├── dashboard/
│   │   ├── layout.tsx
│   │   ├── page.tsx                  # Dashboard
│   │   ├── upload/
│   │   │   └── page.tsx              # Upload drawing
│   │   ├── detection/
│   │   │   └── [projectId]/page.tsx  # Detection view
│   │   ├── review/
│   │   │   └── [projectId]/page.tsx  # Review & confirm
│   │   ├── boq/
│   │   │   └── [projectId]/page.tsx  # BOQ summary & export
│   │   ├── symbol-library/
│   │   │   └── page.tsx              # Symbol library CRUD
│   │   └── projects/
│   │       └── page.tsx              # Projects list
│   └── api/                          # Optional API routes
│
├── components/
│   ├── Canvas/
│   │   ├── DrawingCanvas.tsx         # Main canvas viewer
│   │   ├── Marker.tsx                # Marker on canvas
│   │   └── AnnotationLayer.tsx       # QTY labels
│   ├── Upload/
│   │   ├── FileUpload.tsx            # File upload UI
│   │   └── ProgressBar.tsx           # Upload progress
│   ├── SymbolLibrary/
│   │   ├── SymbolList.tsx            # Symbol list view
│   │   ├── SymbolForm.tsx            # Create/edit symbol
│   │   └── SymbolSampleUpload.tsx    # Upload symbol image
│   ├── Review/
│   │   ├── ReviewTable.tsx           # Detections table
│   │   ├── ConfirmModal.tsx          # Confirm dialog
│   │   └── EditDetectionModal.tsx    # Edit detection
│   ├── BOQ/
│   │   ├── BOQSummary.tsx            # Summary table
│   │   ├── ExportButton.tsx          # Export dropdown
│   │   └── DetailedTakeoff.tsx       # Detailed table
│   ├── Common/
│   │   ├── Header.tsx                # App header
│   │   ├── Sidebar.tsx               # Navigation sidebar
│   │   ├── Button.tsx
│   │   ├── Modal.tsx
│   │   ├── Tabs.tsx
│   │   └── Loading.tsx
│   └── index.ts
│
├── lib/
│   ├── types.ts                      # TypeScript interfaces
│   ├── constants.ts                  # Constants
│   ├── utils.ts                      # Helper functions
│   ├── storage.ts                    # IndexedDB wrapper
│   └── api/
│       ├── opencv.ts                 # OpenCV.js wrapper
│       ├── tesseract.ts              # Tesseract.js wrapper
│       ├── pdf.ts                    # PDF.js wrapper
│       └── export.ts                 # Excel/CSV export
│
├── store/
│   ├── useProjectStore.ts            # Project state (Zustand)
│   ├── useDetectionStore.ts          # Detection state
│   ├── useSymbolStore.ts             # Symbol library state
│   └── useUIStore.ts                 # UI state
│
├── styles/
│   └── globals.css                   # Global styles
│
├── public/
│   ├── opencv.js                     # OpenCV.js library
│   └── tesseract/                    # Tesseract language files
│
├── .env.local.example
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── package.json
├── Dockerfile                        # Optional
├── docker-compose.yml                # Optional
├── README.md
└── DEVELOPMENT.md
```

---

## **Data Models (TypeScript)**

```typescript
// Project
interface Project {
  id: string
  name: string
  createdAt: Date
  updatedAt: Date
  drawings: Drawing[]
}

// Drawing
interface Drawing {
  id: string
  projectId: string
  filename: string
  fileType: 'pdf' | 'image'
  numPages: number
  images: string[] // Base64 images
  createdAt: Date
}

// Symbol Library
interface SymbolLibrary {
  id: string
  projectId: string
  name: string
  equipmentId: string
  system: 'PA' | 'WiFi' | 'CCTV' | 'Access Control' | ...
  description: string
  samples: SymbolSample[] // Multiple symbol images
  createdAt: Date
}

interface SymbolSample {
  id: string
  libraryId: string
  image: string // Base64
  createdAt: Date
}

// Detection
interface Detection {
  id: string
  drawingId: string
  libraryId: string
  page: number
  x: number
  y: number
  width: number
  height: number
  confidence: number
  multiplier: number // X2, X3, X4
  quantity: number // confidence * multiplier
  status: 'pending' | 'confirmed' | 'rejected'
  createdAt: Date
  confirmedAt?: Date
  confirmedBy?: string
}

// BOQ Item
interface BOQItem {
  id: string
  projectId: string
  equipmentId: string
  equipmentName: string
  system: string
  quantity: number
  unit: string
  drawingCount: number // Số trang sử dụng
}
```

---

## **Storage Architecture (IndexedDB)**

```
Database: elv_takeoff_db

Stores:
├── projects
│   └── [projectId]
├── drawings
│   └── [drawingId]
├── symbol_libraries
│   └── [libraryId]
├── symbol_samples
│   └── [sampleId]
├── detections
│   └── [detectionId]
├── boq_items
│   └── [boqId]
└── settings
    └── [key]
```

---

## **Phase 1: Chi Tiết (Days 1-3)**

### Deliverables
1. ✅ Next.js project setup
2. ✅ Landing page + Dashboard
3. ✅ Upload form (PDF/Image)
4. ✅ PDF.js integration (PDF → Images)
5. ✅ IndexedDB storage setup
6. ✅ Symbol Library UI (CRUD)
7. ✅ OpenCV.js template matching
8. ✅ Canvas viewer with detections
9. ✅ Confidence score display
10. ✅ Basic styling

### Test Cases
- Upload PDF (multi-page) → Extract all pages
- Upload PNG/JPG → Display directly
- Add 3 symbol samples → Detect on canvas
- Show 10+ detections with bounding box
- Display confidence 85-95%

---

## **Cách Chạy**

```bash
# Clone repo
git clone https://github.com/duyquang872005-oss/elv-takeoff-tool.git
cd elv-takeoff-tool

# Install dependencies
npm install

# Run development server
npm run dev

# Open http://localhost:3000
```

---

## **Notes**
- ✅ No backend server needed
- ✅ 100% browser-based
- ✅ Local storage (IndexedDB)
- ✅ Offline capable
- ✅ Export to Excel/CSV/PDF
- ✅ Deploy anywhere (Vercel, GitHub Pages, etc.)
