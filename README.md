// App.js - داشبورد راننده (نقشه با لودینگ)
import React, { useState, useEffect } from 'react';
import { MapContainer, TileLayer, Marker, Popup } from 'react-leaflet';
import 'leaflet/dist/leaflet.css';
import L from 'leaflet'; // برای آیکون سفارشی

// آیکون کامیون سفارشی
const truckIcon = L.icon({
  iconUrl: 'https://example.com/truck-icon.png', // لوگوی کامیون
  iconSize: [38, 38],
});

function DriverMap() {
  const [position, setPosition] = useState([35.6892, 51.3890]); // تهران پیش‌فرض
  const [loading, setLoading] = useState(0); // درصد لودینگ

  useEffect(() => {
    // GPS real-time
    navigator.geolocation.watchPosition((pos) => {
      setPosition([pos.coords.latitude, pos.coords.longitude]);
      // فرستادن به سرور via Socket.io (در پروژه واقعی)
    });
  }, []);

  const updateLoading = (e) => {
    const newLoading = e.target.value;
    setLoading(newLoading);
    // آپدیت real-time به سرور
    // socket.emit('updateLoading', { loading: newLoading, position });
  };

  return (
    <div className="h-screen flex flex-col">
      <h1 className="text-xl font-bold p-4">داشبورد راننده - نقشه</h1>
      
      {/* اسلایدر لودینگ */}
      <div className="p-4 bg-gray-100">
        <label>میزان پر شدن بار: {loading}%</label>
        <input
          type="range"
          min="0"
          max="100"
          value={loading}
          onChange={updateLoading}
          className="w-full"
        />
        {/* نمایش بصری لودینگ */}
        <div className="w-full bg-gray-200 rounded-full h-4">
          <div
            className="bg-green-600 h-4 rounded-full transition-all"
            style={{ width: `${loading}%` }}
          ></div>
        </div>
      </div>

      {/* نقشه */}
      <MapContainer center={position} zoom={13} className="flex-1">
        <TileLayer url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png" />
        <Marker position={position} icon={truckIcon}>
          <Popup>
            <div>
              <h3>کامیون شما</h3>
              <p>لودینگ: {loading}%</p>
              {/* لودینگ بار روی نقشه */}
              <div className="w-20 bg-gray-200 rounded-full h-2">
                <div className="bg-blue-600 h-2 rounded-full" style={{ width: `${loading}%` }}></div>
              </div>
            </div>
          </Popup>
        </Marker>
      </MapContainer>
    </div>
  );
}

export default DriverMap;
