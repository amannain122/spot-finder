# Spot Finder — Smart Parking Solution

Computer-vision detection of available parking spots with a dashboard and booking interface, aimed at making parking more accessible, convenient, and sustainable.

## Problem
Drivers circle lots looking for a space while other lots sit underutilized. That wastes time and fuel and adds congestion. Spot Finder uses camera-based detection to show which spots are actually free, in real time, so drivers and lot operators can act on live data instead of guessing.

## Data
Parking-lot imagery/video processed by the detection pipeline. The repository includes a YOLOv8 model (`yolov8s.pt`), setup guides (`SpotFinder_Project_Setup_Guide.pdf`, including a CPU variant), and demo images for detection, dashboard, and mobile views under `src/images/`.

## Approach
- **Detection:** YOLOv8 (Ultralytics, PyTorch) with OpenCV identifies vehicles and empty spots in lot imagery.
- **Backend:** Python/Flask server (`server/`) serving parking availability.
- **Frontend:** React + TypeScript (Next.js), Redux, and Material-UI dashboard showing spot availability, duration, fare, and parking patterns; a mobile-style interface lets users select and book a spot.
- **Deployment:** Web app deployed on Vercel; Docker support included.

![Real-time parking detection](src/images/real_time.png)
![User dashboard](src/images/dashboard.png)
![Mobile app interface](src/images/app_frontend.png)

Live demo: https://spot-find.vercel.app

## Results
Working end-to-end prototype: real-time spot detection highlighted on lot imagery, a dashboard view of parking data, and a booking flow in the web/mobile interface, deployed publicly on Vercel. Detection accuracy metrics (precision/recall on a labelled lot dataset) are not yet recorded in the repository and should be added before making quantitative claims.

## Tech stack
Python · PyTorch · Ultralytics YOLOv8 · OpenCV · Flask · React · TypeScript · Next.js · Redux · Material-UI · Docker · Vercel

## How to run
Prerequisites: Node.js 18+, yarn or npm. Python dependencies are in `requirements.txt`.
```bash
git clone https://github.com/amannain122/spot-finder.git
cd spot-finder/client
yarn install
yarn dev
```
Or with Docker:
```bash
docker build -t spot-finder-app:1.0 .
docker run -d -p 3001:3001 --name spot-finder spot-finder-app:1.0
```

## Future work
- Publish detection metrics on a labelled parking dataset and add per-spot occupancy tracking over time.
- Add lot-operator analytics: peak hours, turnover, and pricing recommendations from occupancy patterns.
- Connect live camera streams and push notifications when a booked spot frees up.

---
Built by [Aman Nain](https://github.com/amannain122) · [LinkedIn](https://www.linkedin.com/in/amannain122)
