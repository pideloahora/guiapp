<!doctype html>
<html lang="es">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#25D366">
  <meta name="description" content="Pide comida de tus restaurantes favoritos por WhatsApp">
  <title>FoodApp - Pedidos por WhatsApp</title>
  <style>
    body {
      box-sizing: border-box;
    }
    
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html, body {
      height: 100%;
      width: 100%;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
      color: #212529;
      overflow-x: hidden;
    }

    /* Loading Skeleton Styles */
    .loading-overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: #ffffff;
      z-index: 9999;
      display: flex;
      flex-direction: column;
    }

    .loading-overlay.hidden {
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.4s ease;
    }

    .skeleton {
      background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
      background-size: 200% 100%;
      animation: shimmer 1.5s infinite;
    }

    @keyframes shimmer {
      0% {
        background-position: 200% 0;
      }
      100% {
        background-position: -200% 0;
      }
    }

    .skeleton-header {
      width: 100%;
      height: 72px;
      background: #25D366;
      display: flex;
      align-items: center;
      padding: 16px 20px;
      gap: 12px;
    }

    .skeleton-logo {
      width: 40px;
      height: 40px;
      background: rgba(255, 255, 255, 0.3);
      border-radius: 50%;
    }

    .skeleton-title {
      width: 120px;
      height: 24px;
      background: rgba(255, 255, 255, 0.3);
      border-radius: 4px;
    }

    .skeleton-content {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
    }

    .skeleton-carousel {
      margin-bottom: 24px;
    }

    .skeleton-carousel-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .skeleton-carousel-title {
      width: 140px;
      height: 24px;
      border-radius: 4px;
    }

    .skeleton-carousel-controls {
      display: flex;
      gap: 8px;
    }

    .skeleton-carousel-btn {
      width: 36px;
      height: 36px;
      border-radius: 50%;
    }

    .skeleton-carousel-items {
      display: flex;
      gap: 16px;
      overflow: hidden;
    }

    .skeleton-carousel-item {
      min-width: 280px;
      max-width: 280px;
      height: 280px;
      border-radius: 16px;
    }

    .skeleton-search {
      width: 100%;
      height: 50px;
      border-radius: 12px;
      margin-bottom: 24px;
    }

    .skeleton-section-title {
      width: 160px;
      height: 24px;
      border-radius: 4px;
      margin-bottom: 16px;
    }

    .skeleton-categories {
      display: flex;
      gap: 16px;
      margin-bottom: 24px;
      overflow: hidden;
    }

    .skeleton-category {
      min-width: 90px;
      height: 110px;
      border-radius: 16px;
    }

    .skeleton-restaurants {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
    }

    .skeleton-restaurant {
      height: 280px;
      border-radius: 16px;
    }

    .app-container {
      width: 100%;
      max-width: 100%;
      min-height: 100%;
      background: #ffffff;
      position: relative;
    }

    /* Header */
    .header {
      width: 100%;
      background: #25D366;
      padding: 16px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 8px rgba(37, 211, 102, 0.3);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo-section {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .logo-icon {
      width: 40px;
      height: 40px;
      background: white;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
    }

    .app-title {
      color: white;
      font-size: 26px;
      font-weight: 700;
    }

    .menu-btn {
      background: none;
      border: none;
      cursor: pointer;
      padding: 8px;
    }

    .menu-icon {
      width: 24px;
      height: 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .menu-icon span {
      width: 100%;
      height: 3px;
      background: white;
      border-radius: 2px;
    }

    /* Featured Carousel */
    .featured-carousel {
      width: 100%;
      background: white;
      padding: 20px 0;
      overflow: hidden;
      position: relative;
    }

    .carousel-container {
      padding: 0 20px;
    }

    .carousel-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .carousel-title {
      font-size: 20px;
      font-weight: 700;
      color: #212529;
    }

    .carousel-controls {
      display: flex;
      gap: 8px;
    }

    .carousel-btn {
      width: 36px;
      height: 36px;
      background: #f8f9fa;
      border: none;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 18px;
      color: #495057;
      transition: all 0.2s;
    }

    .carousel-btn:hover {
      background: #25D366;
      color: white;
    }

    .carousel-btn:disabled {
      opacity: 0.3;
      cursor: not-allowed;
      background: #f8f9fa;
      color: #495057;
    }

    .carousel-track {
      display: flex;
      gap: 16px;
      overflow-x: auto;
      scroll-behavior: smooth;
      scrollbar-width: none;
      -ms-overflow-style: none;
      padding-bottom: 8px;
    }

    .carousel-track::-webkit-scrollbar {
      display: none;
    }

    .carousel-item {
      min-width: 280px;
      max-width: 280px;
      background: white;
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
      transition: transform 0.3s, box-shadow 0.3s;
      cursor: pointer;
      position: relative;
    }

    .carousel-item:hover {
      transform: translateY(-4px);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.18);
    }

    .carousel-item-image {
      width: 100%;
      height: 160px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 64px;
      position: relative;
      overflow: hidden;
    }

    .carousel-badge {
      position: absolute;
      top: 12px;
      right: 12px;
      background: #FFD700;
      color: #212529;
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 4px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
    }

    .carousel-item-content {
      padding: 16px;
    }

    .carousel-item-title {
      font-size: 18px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 4px;
    }

    .carousel-item-subtitle {
      font-size: 15px;
      color: #6c757d;
      margin-bottom: 8px;
    }

    .carousel-item-description {
      font-size: 14px;
      color: #495057;
      line-height: 1.5;
      margin-bottom: 12px;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .carousel-item-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .carousel-item-info {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .carousel-item-rating {
      display: flex;
      align-items: center;
      gap: 3px;
      font-size: 15px;
      font-weight: 600;
    }

    .carousel-item-price {
      font-size: 20px;
      font-weight: 700;
      color: #25D366;
    }

    .carousel-dots {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-top: 16px;
    }

    .carousel-dot {
      width: 8px;
      height: 8px;
      background: #dee2e6;
      border-radius: 50%;
      transition: all 0.3s;
      cursor: pointer;
    }

    .carousel-dot.active {
      width: 24px;
      border-radius: 4px;
      background: #25D366;
    }

    /* Search Section */
    .search-section {
      padding: 20px;
      background: white;
    }

    .search-container {
      position: relative;
    }

    .search-input {
      width: 100%;
      padding: 16px 48px 16px 48px;
      border: 2px solid #e9ecef;
      border-radius: 12px;
      font-size: 17px;
      transition: border-color 0.3s;
      font-family: inherit;
    }

    .search-input:focus {
      outline: none;
      border-color: #25D366;
    }

    .search-icon {
      position: absolute;
      left: 16px;
      top: 50%;
      transform: translateY(-50%);
      width: 20px;
      height: 20px;
      color: #6c757d;
      pointer-events: none;
    }

    .clear-search-btn {
      position: absolute;
      right: 12px;
      top: 50%;
      transform: translateY(-50%);
      width: 32px;
      height: 32px;
      background: #e9ecef;
      border: none;
      border-radius: 50%;
      font-size: 20px;
      color: #6c757d;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background 0.2s;
    }

    .clear-search-btn:hover {
      background: #dee2e6;
    }

    /* Search Results */
    .search-results {
      margin-top: 20px;
      animation: fadeIn 0.3s ease;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(-10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .search-results-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .search-results-title {
      font-size: 18px;
      font-weight: 700;
      color: #212529;
    }

    .search-results-count {
      font-size: 14px;
      color: #6c757d;
      font-weight: 600;
    }

    .search-results-content {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .search-result-item {
      background: white;
      border: 2px solid #e9ecef;
      border-radius: 12px;
      padding: 12px;
      display: flex;
      gap: 12px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .search-result-item:hover {
      border-color: #25D366;
      background: #f0fdf4;
      transform: translateX(4px);
    }

    .search-result-icon {
      width: 60px;
      height: 60px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 32px;
      flex-shrink: 0;
    }

    .search-result-info {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .search-result-name {
      font-size: 17px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 4px;
    }

    .search-result-type {
      font-size: 15px;
      color: #6c757d;
      margin-bottom: 4px;
    }

    .search-result-restaurant {
      font-size: 14px;
      color: #25D366;
      font-weight: 600;
    }

    .search-result-meta {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      color: #6c757d;
    }

    .no-results {
      text-align: center;
      padding: 40px 20px;
    }

    .no-results-icon {
      font-size: 48px;
      margin-bottom: 12px;
    }

    .no-results-text {
      font-size: 16px;
      font-weight: 600;
      color: #495057;
      margin-bottom: 4px;
    }

    .no-results-suggestion {
      font-size: 14px;
      color: #6c757d;
    }

    /* Categories */
    .categories-section {
      padding: 24px 0;
      background: #f8f9fa;
    }

    .section-title {
      font-size: 24px;
      font-weight: 700;
      margin-bottom: 16px;
      color: #212529;
      padding: 0 20px;
    }

    .categories-carousel-container {
      position: relative;
      padding: 0 20px;
    }

    .categories-grid {
      display: flex;
      gap: 16px;
      overflow-x: auto;
      scroll-behavior: smooth;
      scrollbar-width: none;
      -ms-overflow-style: none;
      padding-bottom: 8px;
    }

    .categories-grid::-webkit-scrollbar {
      display: none;
    }

    .category-card {
      background: white;
      border-radius: 16px;
      padding: 16px 12px;
      text-align: center;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
      min-width: 90px;
      flex-shrink: 0;
      border: 3px solid transparent;
    }

    .category-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
    }

    .category-card.active {
      background: #f0fdf4;
      border-color: transparent;
      transform: translateY(-2px);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    }

    .category-icon {
      font-size: 36px;
      margin-bottom: 8px;
    }

    .category-name {
      font-size: 15px;
      font-weight: 600;
      color: #495057;
      white-space: nowrap;
    }

    /* Restaurants */
    .restaurants-section {
      padding: 24px 20px;
      background: white;
    }

    .restaurants-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
    }

    .restaurant-card {
      background: white;
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
      transition: transform 0.2s, box-shadow 0.2s;
      display: flex;
      flex-direction: column;
    }

    .restaurant-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
    }

    .restaurant-image {
      width: 100%;
      height: 120px;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 48px;
      position: relative;
    }

    .restaurant-profile {
      position: absolute;
      bottom: -25px;
      left: 50%;
      transform: translateX(-50%);
      width: 50px;
      height: 50px;
      border-radius: 50%;
      background: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 28px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
      border: 3px solid white;
    }

    .restaurant-image.pizza {
      background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    }

    .restaurant-image.sushi {
      background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
    }

    .restaurant-image.burger {
      background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
    }

    .restaurant-image.healthy {
      background: linear-gradient(135deg, #30cfd0 0%, #330867 100%);
    }

    .restaurant-info {
      padding: 32px 12px 12px 12px;
      display: flex;
      flex-direction: column;
      flex: 1;
    }

    .restaurant-header {
      text-align: center;
      margin-bottom: 8px;
    }

    .restaurant-name {
      font-size: 17px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 4px;
    }

    .restaurant-type {
      font-size: 14px;
      color: #6c757d;
      margin-bottom: 8px;
    }

    .restaurant-details {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .rating {
      display: flex;
      align-items: center;
      gap: 3px;
      color: #FFA500;
      font-size: 14px;
      font-weight: 600;
    }

    .delivery-time {
      display: flex;
      align-items: center;
      gap: 3px;
      color: #6c757d;
      font-size: 13px;
    }

    .restaurant-status {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px 10px;
      border-radius: 12px;
      font-size: 11px;
      font-weight: 600;
      margin-bottom: 8px;
    }

    .restaurant-status.open {
      background: #d4edda;
      color: #155724;
    }

    .restaurant-status.closed {
      background: #f8d7da;
      color: #721c24;
    }

    .restaurant-closed-overlay {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(255, 255, 255, 0.85);
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 16px;
      z-index: 5;
    }

    .closed-message {
      text-align: center;
      padding: 20px;
    }

    .closed-icon {
      font-size: 32px;
      margin-bottom: 8px;
    }

    .closed-text {
      font-size: 14px;
      font-weight: 700;
      color: #721c24;
      margin-bottom: 4px;
    }

    .closed-subtext {
      font-size: 12px;
      color: #495057;
    }

    .whatsapp-btn {
      width: 100%;
      background: #25D366;
      color: white;
      border: none;
      border-radius: 10px;
      padding: 12px 8px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: background 0.2s;
      font-family: inherit;
      margin-top: auto;
    }

    .whatsapp-btn:hover {
      background: #128C7E;
    }

    .whatsapp-icon {
      width: 18px;
      height: 18px;
    }

    .whatsapp-text {
      display: none;
    }

    @media (min-width: 400px) {
      .whatsapp-text {
        display: inline;
      }
      
      .whatsapp-btn {
        font-size: 14px;
        padding: 12px 10px;
      }
      
      .whatsapp-icon {
        width: 20px;
        height: 20px;
      }
    }

    /* Background decorations */
    .bg-decoration {
      position: fixed;
      opacity: 0.03;
      pointer-events: none;
      z-index: 0;
    }

    .bg-decoration.top-left {
      top: 100px;
      left: -50px;
      font-size: 120px;
      transform: rotate(-15deg);
    }

    .bg-decoration.top-right {
      top: 200px;
      right: -50px;
      font-size: 100px;
      transform: rotate(15deg);
    }

    .bg-decoration.bottom-left {
      bottom: 150px;
      left: -30px;
      font-size: 110px;
      transform: rotate(25deg);
    }

    /* Profile View */
    .profile-view {
      display: none;
      width: 100%;
      min-height: 100%;
      background: white;
      position: absolute;
      top: 0;
      left: 0;
      z-index: 200;
    }

    .profile-view.active {
      display: block;
    }

    .profile-header {
      position: relative;
      height: 200px;
    }

    .profile-banner {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 80px;
    }

    .back-btn {
      position: absolute;
      top: 16px;
      left: 16px;
      width: 40px;
      height: 40px;
      background: white;
      border: none;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
      font-size: 20px;
      z-index: 10;
    }

    .profile-avatar {
      position: absolute;
      bottom: -40px;
      left: 50%;
      transform: translateX(-50%);
      width: 80px;
      height: 80px;
      border-radius: 50%;
      background: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 48px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
      border: 4px solid white;
    }

    .profile-info {
      padding: 50px 20px 20px 20px;
      text-align: center;
      background: white;
    }

    .profile-name {
      font-size: 24px;
      font-weight: 700;
      margin-bottom: 4px;
      color: #212529;
    }

    .profile-type {
      font-size: 14px;
      color: #6c757d;
      margin-bottom: 12px;
    }

    .profile-stats {
      display: flex;
      justify-content: center;
      gap: 24px;
      margin-bottom: 16px;
    }

    .profile-description {
      font-size: 14px;
      color: #495057;
      line-height: 1.6;
      margin-bottom: 20px;
    }

    .profile-actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      margin-bottom: 20px;
    }

    .share-btn {
      background: #25D366;
      color: white;
      border: none;
      border-radius: 12px;
      padding: 12px 24px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: background 0.2s;
      font-family: inherit;
    }

    .share-btn:hover {
      background: #128C7E;
    }

    .favorite-btn {
      background: #f8f9fa;
      color: #495057;
      border: 2px solid #e9ecef;
      border-radius: 12px;
      padding: 12px 24px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: all 0.2s;
      font-family: inherit;
    }

    .favorite-btn:hover {
      background: #e9ecef;
      border-color: #dc3545;
    }

    .favorite-btn.active {
      background: #fff0f0;
      color: #dc3545;
      border-color: #dc3545;
    }

    .share-icon {
      font-size: 18px;
    }

    .favorite-icon {
      transition: transform 0.2s;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .favorite-icon svg {
      width: 18px;
      height: 18px;
      stroke: currentColor;
      fill: none;
      transition: all 0.3s ease;
    }

    .favorite-btn.active .favorite-icon svg {
      fill: currentColor;
      stroke: currentColor;
    }

    .favorite-btn.active .favorite-icon {
      animation: heartBeat 0.3s ease;
    }

    @keyframes heartBeat {
      0%, 100% {
        transform: scale(1);
      }
      25% {
        transform: scale(1.3);
      }
      50% {
        transform: scale(0.9);
      }
      75% {
        transform: scale(1.2);
      }
    }

    .favorite-badge {
      position: absolute;
      top: 12px;
      left: 12px;
      width: 36px;
      height: 36px;
      background: rgba(255, 255, 255, 0.95);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
      cursor: pointer;
      transition: all 0.2s;
      z-index: 10;
      backdrop-filter: blur(10px);
    }

    .favorite-badge:hover {
      transform: scale(1.1);
      background: rgba(255, 255, 255, 1);
    }

    .favorite-badge.active {
      background: rgba(220, 53, 69, 0.1);
    }

    .favorite-badge svg {
      width: 18px;
      height: 18px;
      stroke: #495057;
      fill: none;
      transition: all 0.3s ease;
    }

    .favorite-badge.active svg {
      stroke: #dc3545;
      fill: #dc3545;
    }

    .favorites-section {
      padding: 24px 20px;
      background: white;
      min-height: calc(100vh - 160px);
    }

    .favorites-empty {
      text-align: center;
      padding: 60px 20px;
    }

    .favorites-empty-icon {
      font-size: 64px;
      margin-bottom: 16px;
      opacity: 0.5;
    }

    .favorites-empty-title {
      font-size: 20px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 8px;
    }

    .favorites-empty-text {
      font-size: 15px;
      color: #6c757d;
      line-height: 1.5;
      margin-bottom: 24px;
    }

    .browse-restaurants-btn {
      background: #25D366;
      color: white;
      border: none;
      border-radius: 12px;
      padding: 14px 28px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: background 0.2s;
      font-family: inherit;
    }

    .browse-restaurants-btn:hover {
      background: #128C7E;
    }

    .favorites-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 16px;
      margin-top: 20px;
    }

    /* Share Modal */
    .share-modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.7);
      z-index: 600;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .share-modal.active {
      display: flex;
    }

    .share-modal-content {
      background: white;
      border-radius: 20px;
      width: 100%;
      max-width: 400px;
      overflow: hidden;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    }

    .share-modal-header {
      padding: 20px;
      border-bottom: 2px solid #f8f9fa;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .share-modal-title {
      font-size: 18px;
      font-weight: 700;
      color: #212529;
    }

    .share-modal-body {
      padding: 24px 20px;
    }

    .share-link-container {
      background: #f8f9fa;
      border: 2px solid #e9ecef;
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 20px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .share-link-text {
      flex: 1;
      font-size: 13px;
      color: #495057;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .copy-link-btn {
      background: #25D366;
      color: white;
      border: none;
      border-radius: 8px;
      padding: 8px 16px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
      white-space: nowrap;
      font-family: inherit;
    }

    .copy-link-btn:hover {
      background: #128C7E;
    }

    .copy-link-btn.copied {
      background: #28a745;
    }

    .share-options-title {
      font-size: 14px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 12px;
    }

    .share-options-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    .share-option {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      padding: 12px;
      border-radius: 12px;
      transition: background 0.2s;
    }

    .share-option:hover {
      background: #f8f9fa;
    }

    .share-option-icon {
      width: 48px;
      height: 48px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      transition: transform 0.2s;
    }

    .share-option:hover .share-option-icon {
      transform: scale(1.1);
    }

    .share-option-icon.whatsapp {
      background: #25D366;
    }

    .share-option-icon.facebook {
      background: #1877F2;
    }

    .share-option-icon.twitter {
      background: #1DA1F2;
    }

    .share-option-icon.telegram {
      background: #0088cc;
    }

    .share-option-name {
      font-size: 11px;
      font-weight: 600;
      color: #495057;
      text-align: center;
    }

    .share-toast {
      position: fixed;
      bottom: 80px;
      left: 50%;
      transform: translateX(-50%) translateY(100px);
      background: #212529;
      color: white;
      padding: 12px 20px;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 600;
      z-index: 700;
      opacity: 0;
      transition: all 0.3s ease;
      pointer-events: none;
    }

    .share-toast.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }

    /* Bottom Navigation */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: white;
      box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.1);
      z-index: 250;
      display: flex;
      justify-content: space-around;
      align-items: center;
      padding: 8px 0 max(8px, env(safe-area-inset-bottom));
      border-top: 1px solid #e9ecef;
    }

    .bottom-nav-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      padding: 8px 16px;
      cursor: pointer;
      transition: all 0.2s;
      border-radius: 12px;
      position: relative;
      flex: 1;
      max-width: 100px;
    }

    .bottom-nav-item:hover {
      background: #f8f9fa;
    }

    .bottom-nav-item.active {
      background: #f0fdf4;
    }

    .bottom-nav-icon {
      font-size: 24px;
      transition: transform 0.2s;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #6c757d;
    }

    .bottom-nav-item.active .bottom-nav-icon {
      transform: scale(1.1);
      color: #25D366;
    }

    .bottom-nav-icon svg {
      transition: all 0.2s;
    }

    .bottom-nav-badge {
      position: absolute;
      top: -4px;
      right: -4px;
      background: #DC3545;
      color: white;
      border-radius: 10px;
      padding: 2px 6px;
      font-size: 10px;
      font-weight: 700;
      min-width: 18px;
      text-align: center;
      border: 2px solid white;
    }

    .bottom-nav-label {
      font-size: 12px;
      font-weight: 600;
      color: #6c757d;
      transition: color 0.2s;
    }

    .bottom-nav-item.active .bottom-nav-label {
      color: #25D366;
    }

    /* Adjust body padding for bottom nav */
    .app-container {
      padding-bottom: 80px;
    }

    /* Update cart container position */
    .cart-container {
      bottom: 90px;
    }

    /* Menu Items */
    .menu-section {
      padding: 20px;
      background: #f8f9fa;
    }

    .menu-title {
      font-size: 20px;
      font-weight: 700;
      margin-bottom: 16px;
      color: #212529;
    }

    .category-tabs {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      margin-bottom: 16px;
      padding-bottom: 8px;
      scrollbar-width: thin;
    }

    .category-tabs::-webkit-scrollbar {
      height: 4px;
    }

    .category-tabs::-webkit-scrollbar-thumb {
      background: #dee2e6;
      border-radius: 2px;
    }

    .category-tab {
      padding: 10px 16px;
      background: white;
      border: 2px solid #e9ecef;
      border-radius: 20px;
      cursor: pointer;
      font-size: 13px;
      font-weight: 600;
      color: #495057;
      white-space: nowrap;
      transition: all 0.2s;
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .category-tab:hover {
      border-color: #25D366;
      background: #f0fdf4;
    }

    .category-tab.active {
      border-color: #25D366;
      background: #25D366;
      color: white;
    }

    .menu-items {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }

    .menu-item {
      background: white;
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .menu-item:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.12);
    }

    .menu-item-icon {
      width: 100%;
      height: 80px;
      background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 36px;
      margin-bottom: 10px;
      flex-shrink: 0;
    }

    .menu-item-details {
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .menu-item-name {
      font-size: 16px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 4px;
    }

    .menu-item-desc {
      font-size: 13px;
      color: #6c757d;
      margin-bottom: 8px;
      line-height: 1.4;
    }

    .menu-item-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: auto;
    }

    .menu-item-price {
      font-size: 18px;
      font-weight: 700;
      color: #25D366;
    }

    .add-btn {
      background: #25D366;
      color: white;
      border: none;
      border-radius: 8px;
      padding: 8px 14px;
      font-size: 20px;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.2s;
      font-family: inherit;
      min-width: 36px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .add-btn:hover {
      background: #128C7E;
    }

    .add-btn-text {
      display: none;
    }

    @media (min-width: 768px) {
      .add-btn {
        font-size: 14px;
        padding: 8px 14px;
      }
      
      .add-btn-text {
        display: inline;
      }
    }

    /* Modal de personalización */
    .modal-overlay {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.7);
      z-index: 400;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .modal-overlay.active {
      display: flex;
    }

    .modal-content {
      background: white;
      border-radius: 16px;
      width: 100%;
      max-width: 500px;
      max-height: 90%;
      overflow-y: auto;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    }

    .modal-header {
      padding: 20px;
      border-bottom: 2px solid #f8f9fa;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      background: white;
      z-index: 10;
      border-radius: 16px 16px 0 0;
    }

    .modal-title {
      font-size: 18px;
      font-weight: 700;
      color: #212529;
    }

    .close-modal-btn {
      width: 32px;
      height: 32px;
      background: #f8f9fa;
      border: none;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 20px;
      color: #495057;
    }

    .close-modal-btn:hover {
      background: #e9ecef;
    }

    .modal-body {
      padding: 20px;
    }

    .option-section {
      margin-bottom: 24px;
    }

    .option-section-title {
      font-size: 15px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 12px;
    }

    .option-required {
      color: #dc3545;
      font-size: 13px;
      font-weight: 600;
    }

    .size-options {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .size-option {
      flex: 1;
      min-width: 80px;
      padding: 12px;
      background: #f8f9fa;
      border: 2px solid #e9ecef;
      border-radius: 10px;
      cursor: pointer;
      text-align: center;
      transition: all 0.2s;
    }

    .size-option:hover {
      border-color: #25D366;
      background: #f0fdf4;
    }

    .size-option.selected {
      border-color: #25D366;
      background: #f0fdf4;
    }

    .size-option-name {
      font-size: 13px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 4px;
    }

    .size-option-price {
      font-size: 12px;
      color: #25D366;
      font-weight: 600;
    }

    .extras-options {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .extra-option {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px;
      background: #f8f9fa;
      border: 2px solid #e9ecef;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.2s;
    }

    .extra-option:hover {
      border-color: #25D366;
      background: #f0fdf4;
    }

    .extra-option.selected {
      border-color: #25D366;
      background: #f0fdf4;
    }

    .extra-option-info {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .extra-checkbox {
      width: 20px;
      height: 20px;
      border: 2px solid #6c757d;
      border-radius: 4px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      transition: all 0.2s;
    }

    .extra-option.selected .extra-checkbox {
      background: #25D366;
      border-color: #25D366;
      color: white;
    }

    .extra-option-name {
      font-size: 14px;
      font-weight: 600;
      color: #212529;
    }

    .extra-option-price {
      font-size: 14px;
      font-weight: 700;
      color: #25D366;
    }

    .modal-footer {
      padding: 20px;
      border-top: 2px solid #f8f9fa;
      position: sticky;
      bottom: 0;
      background: white;
      border-radius: 0 0 16px 16px;
    }

    .add-to-cart-btn {
      width: 100%;
      background: #25D366;
      color: white;
      border: none;
      border-radius: 12px;
      padding: 14px;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      transition: background 0.2s;
      font-family: inherit;
    }

    .add-to-cart-btn:hover {
      background: #128C7E;
    }

    .add-to-cart-btn:disabled {
      background: #e9ecef;
      color: #6c757d;
      cursor: not-allowed;
    }

    /* Cart */
    .cart-container {
      position: fixed;
      bottom: 20px;
      left: 20px;
      right: 20px;
      background: white;
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.15);
      display: none;
      z-index: 300;
    }

    .cart-container.active {
      display: block;
    }

    .cart-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .cart-title {
      font-size: 18px;
      font-weight: 700;
      color: #212529;
    }

    .cart-count {
      background: #25D366;
      color: white;
      border-radius: 12px;
      padding: 4px 10px;
      font-size: 14px;
      font-weight: 600;
    }

    .cart-items {
      max-height: 150px;
      overflow-y: auto;
      margin-bottom: 12px;
    }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 0;
      border-bottom: 1px solid #e9ecef;
    }

    .cart-item:last-child {
      border-bottom: none;
    }

    .cart-item-name {
      font-size: 16px;
      color: #212529;
      flex: 1;
    }

    .cart-item-controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .cart-btn {
      width: 24px;
      height: 24px;
      background: #f8f9fa;
      border: none;
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 16px;
      font-weight: 700;
      color: #495057;
    }

    .cart-btn:hover {
      background: #e9ecef;
    }

    .cart-item-qty {
      font-size: 16px;
      font-weight: 600;
      color: #212529;
      min-width: 20px;
      text-align: center;
    }

    .cart-item-price {
      font-size: 16px;
      font-weight: 700;
      color: #25D366;
      min-width: 70px;
      text-align: right;
    }

    .cart-total {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 0 12px 0;
      border-top: 2px solid #e9ecef;
      margin-bottom: 12px;
    }

    .cart-total-label {
      font-size: 18px;
      font-weight: 700;
      color: #212529;
    }

    .cart-total-price {
      font-size: 22px;
      font-weight: 700;
      color: #25D366;
    }

    .clear-cart-btn {
      width: 100%;
      background: #f8f9fa;
      color: #dc3545;
      border: 2px solid #dc3545;
      border-radius: 12px;
      padding: 12px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      transition: all 0.2s;
      font-family: inherit;
      margin-bottom: 8px;
    }

    .clear-cart-btn:hover {
      background: #dc3545;
      color: white;
    }

    .checkout-btn {
      width: 100%;
      background: #25D366;
      color: white;
      border: none;
      border-radius: 12px;
      padding: 14px;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: background 0.2s;
      font-family: inherit;
    }

    .checkout-btn:hover {
      background: #128C7E;
    }

    /* Checkout Form Modal */
    .checkout-modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background: rgba(0, 0, 0, 0.7);
      z-index: 500;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow-y: auto;
    }

    .checkout-modal.active {
      display: flex;
    }

    .checkout-form-container {
      background: white;
      border-radius: 16px;
      width: 100%;
      max-width: 500px;
      max-height: 90%;
      overflow-y: auto;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    }

    .checkout-header {
      padding: 20px;
      border-bottom: 2px solid #f8f9fa;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      background: white;
      z-index: 10;
      border-radius: 16px 16px 0 0;
    }

    .checkout-title {
      font-size: 20px;
      font-weight: 700;
      color: #212529;
    }

    .checkout-body {
      padding: 20px;
    }

    .form-section {
      margin-bottom: 24px;
    }

    .form-section-title {
      font-size: 16px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .delivery-options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 20px;
    }

    .delivery-option {
      padding: 16px;
      background: #f8f9fa;
      border: 2px solid #e9ecef;
      border-radius: 12px;
      cursor: pointer;
      text-align: center;
      transition: all 0.2s;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .delivery-option:hover {
      border-color: #25D366;
      background: #f0fdf4;
    }

    .delivery-option.selected {
      border-color: #25D366;
      background: #f0fdf4;
    }

    .delivery-option-icon {
      font-size: 32px;
    }

    .delivery-option-name {
      font-size: 14px;
      font-weight: 700;
      color: #212529;
    }

    .delivery-option-desc {
      font-size: 11px;
      color: #6c757d;
    }

    .form-group {
      margin-bottom: 16px;
    }

    .form-label {
      display: block;
      font-size: 14px;
      font-weight: 600;
      color: #212529;
      margin-bottom: 8px;
    }

    .form-label .required {
      color: #dc3545;
    }

    .form-input {
      width: 100%;
      padding: 12px;
      border: 2px solid #e9ecef;
      border-radius: 10px;
      font-size: 14px;
      transition: border-color 0.2s;
      font-family: inherit;
      background: white;
    }

    .form-input:focus {
      outline: none;
      border-color: #25D366;
    }

    .form-input::placeholder {
      color: #adb5bd;
    }

    .form-textarea {
      min-height: 80px;
      resize: vertical;
    }

    .order-summary {
      background: #f8f9fa;
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 20px;
    }

    .order-summary-title {
      font-size: 14px;
      font-weight: 700;
      color: #212529;
      margin-bottom: 12px;
    }

    .order-summary-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 8px 0;
      font-size: 13px;
      color: #495057;
      gap: 12px;
    }

    .order-summary-item-icon {
      width: 40px;
      height: 40px;
      background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
      flex-shrink: 0;
    }

    .order-summary-item-icon.pizza {
      background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    }

    .order-summary-item-icon.sushi {
      background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
    }

    .order-summary-item-icon.burger {
      background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
    }

    .order-summary-item-icon.healthy {
      background: linear-gradient(135deg, #30cfd0 0%, #330867 100%);
    }

    .order-summary-item-details {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .order-summary-item-name {
      font-weight: 600;
      color: #212529;
    }

    .order-summary-item-price {
      font-weight: 700;
      color: #25D366;
    }

    .order-summary-total {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-top: 12px;
      margin-top: 12px;
      border-top: 2px solid #dee2e6;
      font-size: 18px;
      font-weight: 700;
      color: #212529;
    }

    .order-summary-total .price {
      color: #25D366;
    }

    .checkout-footer {
      padding: 20px;
      border-top: 2px solid #f8f9fa;
      position: sticky;
      bottom: 0;
      background: white;
      border-radius: 0 0 16px 16px;
    }

    .confirm-order-btn {
      width: 100%;
      background: #25D366;
      color: white;
      border: none;
      border-radius: 12px;
      padding: 16px;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: background 0.2s;
      font-family: inherit;
    }

    .confirm-order-btn:hover {
      background: #128C7E;
    }

    .confirm-order-btn:disabled {
      background: #e9ecef;
      color: #6c757d;
      cursor: not-allowed;
    }

    .error-message {
      color: #dc3545;
      font-size: 12px;
      margin-top: 4px;
      display: none;
    }

    .form-group.error .form-input {
      border-color: #dc3545;
    }

    .form-group.error .error-message {
      display: block;
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 </head>
 <body><!-- Loading Skeleton -->
  <div class="loading-overlay" id="loadingOverlay">
   <div class="skeleton-header">
    <div class="skeleton-logo"></div>
    <div class="skeleton-title"></div>
   </div>
   <div class="skeleton-content"><!-- Carousel Skeleton -->
    <div class="skeleton-carousel">
     <div class="skeleton-carousel-header">
      <div class="skeleton-carousel-title skeleton"></div>
      <div class="skeleton-carousel-controls">
       <div class="skeleton-carousel-btn skeleton"></div>
       <div class="skeleton-carousel-btn skeleton"></div>
      </div>
     </div>
     <div class="skeleton-carousel-items">
      <div class="skeleton-carousel-item skeleton"></div>
      <div class="skeleton-carousel-item skeleton"></div>
     </div>
    </div><!-- Search Skeleton -->
    <div class="skeleton-search skeleton"></div><!-- Categories Skeleton -->
    <div class="skeleton-section-title skeleton"></div>
    <div class="skeleton-categories">
     <div class="skeleton-category skeleton"></div>
     <div class="skeleton-category skeleton"></div>
     <div class="skeleton-category skeleton"></div>
     <div class="skeleton-category skeleton"></div>
    </div><!-- Restaurants Skeleton -->
    <div class="skeleton-section-title skeleton"></div>
    <div class="skeleton-restaurants">
     <div class="skeleton-restaurant skeleton"></div>
     <div class="skeleton-restaurant skeleton"></div>
     <div class="skeleton-restaurant skeleton"></div>
     <div class="skeleton-restaurant skeleton"></div>
    </div>
   </div>
  </div><!-- Background Decorations -->
  <div class="bg-decoration top-left">
   🍕
  </div>
  <div class="bg-decoration top-right">
   ��
  </div>
  <div class="bg-decoration bottom-left">
   🍣
  </div>
  <div class="app-container"><!-- Header -->
   <header class="header">
    <div class="logo-section">
     <div class="logo-icon">
      🍽️
     </div>
     <h1 class="app-title" id="appTitle">FoodApp</h1>
    </div><button class="menu-btn" aria-label="Menú">
     <div class="menu-icon"><span></span> <span></span> <span></span>
     </div></button>
   </header><!-- Featured Carousel -->
   <section class="featured-carousel">
    <div class="carousel-container">
     <div class="carousel-header">
      <h2 class="carousel-title">⭐ Destacados</h2>
      <div class="carousel-controls"><button class="carousel-btn" id="carouselPrev" onclick="scrollCarousel('prev')" aria-label="Anterior">���</button> <button class="carousel-btn" id="carouselNext" onclick="scrollCarousel('next')" aria-label="Siguiente">→</button>
      </div>
     </div>
     <div class="carousel-track" id="carouselTrack"><!-- Restaurante destacado 1 -->
      <div class="carousel-item" onclick="openProfile('pizza')">
       <div class="carousel-item-image pizza">
        🍕 
        <div class="carousel-badge">
         ⭐ Popular
        </div>
       </div>
       <div class="carousel-item-content">
        <h3 class="carousel-item-title">Pizza Bella</h3>
        <p class="carousel-item-subtitle">Pizzería italiana</p>
        <p class="carousel-item-description">Las mejores pizzas artesanales con ingredientes frescos e importados</p>
        <div class="carousel-item-footer">
         <div class="carousel-item-info">
          <div class="carousel-item-rating">
           ⭐ 4.8
          </div>
          <div class="delivery-time">
           �� 25-35 min
          </div>
         </div>
        </div>
       </div>
      </div><!-- Item destacado 2 -->
      <div class="carousel-item" onclick="openProfile('sushi')">
       <div class="carousel-item-image sushi">
        🍣 
        <div class="carousel-badge">
         🔥 Top
        </div>
       </div>
       <div class="carousel-item-content">
        <h3 class="carousel-item-title">Sushi Master</h3>
        <p class="carousel-item-subtitle">Comida japonesa</p>
        <p class="carousel-item-description">Auténtica comida japonesa preparada por chefs especializados</p>
        <div class="carousel-item-footer">
         <div class="carousel-item-info">
          <div class="carousel-item-rating">
           ⭐ 4.9
          </div>
          <div class="delivery-time">
           🕐 30-40 min
          </div>
         </div>
        </div>
       </div>
      </div><!-- Item destacado 3 -->
      <div class="carousel-item" onclick="openProfile('burger')">
       <div class="carousel-item-image burger">
        🍔 
        <div class="carousel-badge">
         🆕 Nuevo
        </div>
       </div>
       <div class="carousel-item-content">
        <h3 class="carousel-item-title">Burger House</h3>
        <p class="carousel-item-subtitle">Hamburguesas gourmet</p>
        <p class="carousel-item-description">Hamburguesas gourmet con carne premium y ingredientes frescos</p>
        <div class="carousel-item-footer">
         <div class="carousel-item-info">
          <div class="carousel-item-rating">
           �� 4.7
          </div>
          <div class="delivery-time">
           🕐 20-30 min
          </div>
         </div>
        </div>
       </div>
      </div><!-- Item destacado 4 -->
      <div class="carousel-item" onclick="openProfile('healthy')">
       <div class="carousel-item-image healthy">
        �� 
        <div class="carousel-badge">
         ��� Saludable
        </div>
       </div>
       <div class="carousel-item-content">
        <h3 class="carousel-item-title">Green Life</h3>
        <p class="carousel-item-subtitle">Comida vegetariana</p>
        <p class="carousel-item-description">Opciones saludables y deliciosas 100% vegetarianas y veganas</p>
        <div class="carousel-item-footer">
         <div class="carousel-item-info">
          <div class="carousel-item-rating">
           ⭐ 4.6
          </div>
          <div class="delivery-time">
           🕐 25-35 min
          </div>
         </div>
        </div>
       </div>
      </div><!-- Plato destacado 1 -->
      <div class="carousel-item" onclick="openProfileAndItem('pizza', 'Pizza Margarita')">
       <div class="carousel-item-image pizza">
        🍕 
        <div class="carousel-badge">
         💰 Oferta
        </div>
       </div>
       <div class="carousel-item-content">
        <h3 class="carousel-item-title">Pizza Margarita</h3>
        <p class="carousel-item-subtitle">Pizza Bella</p>
        <p class="carousel-item-description">Salsa de tomate, mozzarella fresca y albahaca italiana</p>
        <div class="carousel-item-footer">
         <div class="carousel-item-info">
          <div class="carousel-item-rating">
           ⭐ 4.8
          </div>
         </div>
         <div class="carousel-item-price">
          Desde $8.990
         </div>
        </div>
       </div>
      </div><!-- Plato destacado 2 -->
      <div class="carousel-item" onclick="openProfileAndItem('sushi', 'Sushi Combinado')">
       <div class="carousel-item-image sushi">
        🍱 
        <div class="carousel-badge">
         ⭐ Favorito
        </div>
       </div>
       <div class="carousel-item-content">
        <h3 class="carousel-item-title">Sushi Combinado</h3>
        <p class="carousel-item-subtitle">Sushi Master</p>
        <p class="carousel-item-description">12 piezas variadas de nigiri y maki del chef</p>
        <div class="carousel-item-footer">
         <div class="carousel-item-info">
          <div class="carousel-item-rating">
           ⭐ 4.9
          </div>
         </div>
         <div class="carousel-item-price">
          Desde $14.990
         </div>
        </div>
       </div>
      </div>
     </div>
     <div class="carousel-dots" id="carouselDots">
      <div class="carousel-dot active" onclick="goToSlide(0)"></div>
      <div class="carousel-dot" onclick="goToSlide(1)"></div>
      <div class="carousel-dot" onclick="goToSlide(2)"></div>
     </div>
    </div>
   </section><!-- Search Section -->
   <section class="search-section">
    <div class="search-container">
     <svg class="search-icon" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
     </svg><input type="search" class="search-input" id="searchInput" placeholder="Buscar restaurantes o platos..." aria-label="Buscar restaurantes o platos" oninput="handleSearch(this.value)"> <button class="clear-search-btn" id="clearSearchBtn" onclick="clearSearch()" style="display: none;">×</button>
    </div><!-- Search Results -->
    <div id="searchResults" class="search-results" style="display: none;">
     <div class="search-results-header">
      <h3 class="search-results-title">Resultados de búsqueda</h3><span class="search-results-count" id="searchResultsCount">0 resultados</span>
     </div>
     <div id="searchResultsContent" class="search-results-content"></div>
    </div>
   </section><!-- Categories Section -->
   <section class="categories-section">
    <h2 class="section-title" id="categoriesTitle">Categorías</h2>
    <div class="categories-carousel-container">
     <div class="categories-grid">
      <div class="category-card active" data-category="todos" onclick="filterByCategory('todos')">
       <div class="category-icon">
        🍽️
       </div>
       <div class="category-name">
        Todos
       </div>
      </div>
      <div class="category-card" data-category="pizza" onclick="filterByCategory('pizza')">
       <div class="category-icon">
        🍕
       </div>
       <div class="category-name">
        Pizza
       </div>
      </div>
      <div class="category-card" data-category="sushi" onclick="filterByCategory('sushi')">
       <div class="category-icon">
        ��
       </div>
       <div class="category-name">
        Sushi
       </div>
      </div>
      <div class="category-card" data-category="rapida" onclick="filterByCategory('rapida')">
       <div class="category-icon">
        🍔
       </div>
       <div class="category-name">
        Rápida
       </div>
      </div>
      <div class="category-card" data-category="saludable" onclick="filterByCategory('saludable')">
       <div class="category-icon">
        ���
       </div>
       <div class="category-name">
        Saludable
       </div>
      </div>
      <div class="category-card" data-category="postres" onclick="filterByCategory('postres')">
       <div class="category-icon">
        🍰
       </div>
       <div class="category-name">
        Postres
       </div>
      </div>
      <div class="category-card" data-category="mexicana" onclick="filterByCategory('mexicana')">
       <div class="category-icon">
        🌮
       </div>
       <div class="category-name">
        Mexicana
       </div>
      </div>
      <div class="category-card" data-category="italiana" onclick="filterByCategory('italiana')">
       <div class="category-icon">
        🍝
       </div>
       <div class="category-name">
        Italiana
       </div>
      </div>
      <div class="category-card" data-category="casera" onclick="filterByCategory('casera')">
       <div class="category-icon">
        🥘
       </div>
       <div class="category-name">
        Casera
       </div>
      </div>
      <div class="category-card" data-category="asiatica" onclick="filterByCategory('asiatica')">
       <div class="category-icon">
        🍜
       </div>
       <div class="category-name">
        Asiática
       </div>
      </div>
      <div class="category-card" data-category="sandwiches" onclick="filterByCategory('sandwiches')">
       <div class="category-icon">
        🥪
       </div>
       <div class="category-name">
        Sándwiches
       </div>
      </div>
     </div>
    </div>
   </section><!-- Restaurants Section -->
   <section class="restaurants-section">
    <h2 class="section-title" id="restaurantsTitle">Restaurantes Populares</h2>
    <div class="restaurants-grid">
     <div class="restaurant-card" data-categories="pizza italiana">
      <div class="restaurant-image pizza">
       🍕 
       <div class="restaurant-profile">
        👨‍🍳
       </div>
       <div class="favorite-badge" data-restaurant="pizza" onclick="toggleFavoriteFromCard(event, 'pizza')">
        <svg id="fav-badge-pizza" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg>
       </div>
      </div>
      <div class="restaurant-info">
       <div class="restaurant-header">
        <h3 class="restaurant-name">Pizza Bella</h3>
        <p class="restaurant-type">Pizzería italiana</p>
       </div>
       <div id="pizza-card-status" class="restaurant-status open">
        �� Abierto
       </div>
       <div class="restaurant-details">
        <div class="rating"><span>⭐</span> <span>4.8</span>
        </div>
        <div class="delivery-time"><span>🕐</span> <span>25-35 min</span>
        </div>
       </div><button class="whatsapp-btn" onclick="openProfile('pizza')"> �� <span class="whatsapp-text">Ver Menú</span> </button>
      </div>
     </div>
     <div class="restaurant-card" data-categories="sushi asiatica">
      <div class="restaurant-image sushi">
       🍣 
       <div class="restaurant-profile">
        👨‍🍳
       </div>
       <div class="favorite-badge" data-restaurant="sushi" onclick="toggleFavoriteFromCard(event, 'sushi')">
        <svg id="fav-badge-sushi" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg>
       </div>
      </div>
      <div class="restaurant-info">
       <div class="restaurant-header">
        <h3 class="restaurant-name">Sushi Master</h3>
        <p class="restaurant-type">Comida japonesa</p>
       </div>
       <div id="sushi-card-status" class="restaurant-status open">
        🟢 Abierto
       </div>
       <div class="restaurant-details">
        <div class="rating"><span>⭐</span> <span>4.9</span>
        </div>
        <div class="delivery-time"><span>🕐</span> <span>30-40 min</span>
        </div>
       </div><button class="whatsapp-btn" onclick="openProfile('sushi')"> ���� <span class="whatsapp-text">Ver Men����</span> </button>
      </div>
     </div>
     <div class="restaurant-card" data-categories="rapida postres">
      <div class="restaurant-image burger">
       🍔 
       <div class="restaurant-profile">
        👨‍🍳
       </div>
       <div class="favorite-badge" data-restaurant="burger" onclick="toggleFavoriteFromCard(event, 'burger')">
        <svg id="fav-badge-burger" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg>
       </div>
      </div>
      <div class="restaurant-info">
       <div class="restaurant-header">
        <h3 class="restaurant-name">Burger House</h3>
        <p class="restaurant-type">Hamburguesas gourmet</p>
       </div>
       <div id="burger-card-status" class="restaurant-status open">
        ��� Abierto
       </div>
       <div class="restaurant-details">
        <div class="rating"><span>������</span> <span>4.7</span>
        </div>
        <div class="delivery-time"><span>🕐</span> <span>20-30 min</span>
        </div>
       </div><button class="whatsapp-btn" onclick="openProfile('burger')"> ��� <span class="whatsapp-text">Ver Menú</span> </button>
      </div>
     </div>
     <div class="restaurant-card" data-categories="saludable postres">
      <div class="restaurant-image healthy">
       �� 
       <div class="restaurant-profile">
        👨‍🍳
       </div>
       <div class="favorite-badge" data-restaurant="healthy" onclick="toggleFavoriteFromCard(event, 'healthy')">
        <svg id="fav-badge-healthy" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg>
       </div>
      </div>
      <div class="restaurant-info">
       <div class="restaurant-header">
        <h3 class="restaurant-name">Green Life</h3>
        <p class="restaurant-type">Comida vegetariana</p>
       </div>
       <div id="healthy-card-status" class="restaurant-status open">
        🟢 Abierto
       </div>
       <div class="restaurant-details">
        <div class="rating"><span>�����</span> <span>4.6</span>
        </div>
        <div class="delivery-time"><span>🕐</span> <span>25-35 min</span>
        </div>
       </div><button class="whatsapp-btn" onclick="openProfile('healthy')"> ��� <span class="whatsapp-text">Ver Menú</span> </button>
      </div>
     </div>
    </div>
   </section><!-- Profile Views -->
   <div id="profile-pizza" class="profile-view">
    <div class="profile-header">
     <div class="profile-banner pizza">
      🍕
     </div><button class="back-btn" onclick="closeProfile()">←</button>
     <div class="profile-avatar">
      👨‍🍳
     </div>
    </div>
    <div class="profile-info">
     <h2 class="profile-name">Pizza Bella</h2>
     <p class="profile-type">Pizzería italiana</p>
     <div class="profile-stats">
      <div class="rating">
       <span>⭐</span><span>4.8</span>
      </div>
      <div class="delivery-time">
       <span>���</span><span>25-35 min</span>
      </div>
     </div>
     <div id="pizza-status-banner"></div>
     <p class="profile-description">Las mejores pizzas artesanales con ingredientes frescos e importados directamente de Italia.</p>
     <div class="profile-actions"><button class="favorite-btn" id="fav-btn-pizza" onclick="toggleFavorite('pizza')"> <span class="favorite-icon" id="fav-icon-pizza">
        <svg viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg></span> <span id="fav-text-pizza">Agregar a Favoritos</span> </button> <button class="share-btn" onclick="openShareModal('Pizza Bella', 'Las mejores pizzas artesanales con ingredientes frescos e importados directamente de Italia. ⭐4.8 🕐25-35 min', 'pizza-bella')"> <span class="share-icon">🔗</span> Compartir </button>
     </div>
     <details style="margin-top: 16px;"><summary style="cursor: pointer; font-weight: 600; color: #212529; font-size: 14px; margin-bottom: 8px;">📅 Ver horarios</summary>
      <div id="pizza-schedule" style="margin-top: 12px; padding: 12px; background: #f8f9fa; border-radius: 8px;"></div>
     </details>
    </div>
    <div class="menu-section">
     <h3 class="menu-title">Menú</h3>
     <div class="category-tabs" id="pizza-tabs">
      <div class="category-tab active" onclick="filterMenuCategory('pizza', 'todas')">
       🍽️ Todas
      </div>
      <div class="category-tab" onclick="filterMenuCategory('pizza', 'pizzas')">
       🍕 Pizzas
      </div>
      <div class="category-tab" onclick="filterMenuCategory('pizza', 'bebestibles')">
       🥤 Bebestibles
      </div>
      <div class="category-tab" onclick="filterMenuCategory('pizza', 'postres')">
       �� Postres
      </div>
     </div>
     <div class="menu-items" id="pizza-menu">
      <div class="menu-item" data-category="pizzas">
       <div class="menu-item-icon">
        🍕
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Pizza Margarita</h4>
        <p class="menu-item-desc">Salsa de tomate, mozzarella fresca, albahaca</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $8.990</span> <button class="add-btn" onclick="openCustomization('Pizza Margarita', 8990, 'pizza')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="pizzas">
       <div class="menu-item-icon">
        🍕
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Pizza Pepperoni</h4>
        <p class="menu-item-desc">Pepperoni premium, queso mozzarella, orégano</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $10.990</span> <button class="add-btn" onclick="openCustomization('Pizza Pepperoni', 10990, 'pizza')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="pizzas">
       <div class="menu-item-icon">
        🍕
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Pizza Cuatro Quesos</h4>
        <p class="menu-item-desc">Mozzarella, gorgonzola, parmesano, provolone</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $11.990</span> <button class="add-btn" onclick="openCustomization('Pizza Cuatro Quesos', 11990, 'pizza')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="bebestibles">
       <div class="menu-item-icon">
        🥤
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Coca Cola 1.5L</h4>
        <p class="menu-item-desc">Bebida gaseosa</p>
        <div class="menu-item-footer"><span class="menu-item-price">$2.490</span> <button class="add-btn" onclick="openCustomization('Coca Cola 1.5L', 2490, 'pizza')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="bebestibles">
       <div class="menu-item-icon">
        🍺
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Cerveza Artesanal</h4>
        <p class="menu-item-desc">330ml - IPA o Lager</p>
        <div class="menu-item-footer"><span class="menu-item-price">$3.990</span> <button class="add-btn" onclick="openCustomization('Cerveza Artesanal', 3990, 'pizza')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="postres">
       <div class="menu-item-icon">
        ����
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Tiramisú</h4>
        <p class="menu-item-desc">Postre italiano tradicional</p>
        <div class="menu-item-footer"><span class="menu-item-price">$4.990</span> <button class="add-btn" onclick="openCustomization('Tiramisú', 4990, 'pizza')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div>
   <div id="profile-sushi" class="profile-view">
    <div class="profile-header">
     <div class="profile-banner sushi">
      🍣
     </div><button class="back-btn" onclick="closeProfile()">←</button>
     <div class="profile-avatar">
      ��‍🍳
     </div>
    </div>
    <div class="profile-info">
     <h2 class="profile-name">Sushi Master</h2>
     <p class="profile-type">Comida japonesa</p>
     <div class="profile-stats">
      <div class="rating">
       <span>⭐</span><span>4.9</span>
      </div>
      <div class="delivery-time">
       <span>🕐</span><span>30-40 min</span>
      </div>
     </div>
     <div id="sushi-status-banner"></div>
     <p class="profile-description">Auténtica comida japonesa preparada por chefs especializados con años de experiencia.</p>
     <div class="profile-actions"><button class="favorite-btn" id="fav-btn-sushi" onclick="toggleFavorite('sushi')"> <span class="favorite-icon" id="fav-icon-sushi">
        <svg viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg></span> <span id="fav-text-sushi">Agregar a Favoritos</span> </button> <button class="share-btn" onclick="openShareModal('Sushi Master', 'Auténtica comida japonesa preparada por chefs especializados con años de experiencia. ⭐4.9 🕐30-40 min', 'sushi-master')"> <span class="share-icon">🔗</span> Compartir </button>
     </div>
     <details style="margin-top: 16px;"><summary style="cursor: pointer; font-weight: 600; color: #212529; font-size: 14px; margin-bottom: 8px;">📅 Ver horarios</summary>
      <div id="sushi-schedule" style="margin-top: 12px; padding: 12px; background: #f8f9fa; border-radius: 8px;"></div>
     </details>
    </div>
    <div class="menu-section">
     <h3 class="menu-title">Menú</h3>
     <div class="category-tabs" id="sushi-tabs">
      <div class="category-tab active" onclick="filterMenuCategory('sushi', 'todas')">
       🍽️ Todas
      </div>
      <div class="category-tab" onclick="filterMenuCategory('sushi', 'sushi')">
       ���� Sushi
      </div>
      <div class="category-tab" onclick="filterMenuCategory('sushi', 'calientes')">
       🍜 Calientes
      </div>
      <div class="category-tab" onclick="filterMenuCategory('sushi', 'bebestibles')">
       🥤 Bebestibles
      </div>
      <div class="category-tab" onclick="filterMenuCategory('sushi', 'postres')">
       🍰 Postres
      </div>
     </div>
     <div class="menu-items" id="sushi-menu">
      <div class="menu-item" data-category="sushi">
       <div class="menu-item-icon">
        🍣
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Sushi Combinado</h4>
        <p class="menu-item-desc">12 piezas variadas de nigiri y maki</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $14.990</span> <button class="add-btn" onclick="openCustomization('Sushi Combinado', 14990, 'sushi')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="sushi">
       <div class="menu-item-icon">
        🍱
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Bento Box</h4>
        <p class="menu-item-desc">Teriyaki, arroz, edamame, ensalada y tempura</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $12.990</span> <button class="add-btn" onclick="openCustomization('Bento Box', 12990, 'sushi')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="calientes">
       <div class="menu-item-icon">
        🍜
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Ramen Especial</h4>
        <p class="menu-item-desc">Caldo de cerdo, fideos, huevo, cebollín</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $9.990</span> <button class="add-btn" onclick="openCustomization('Ramen Especial', 9990, 'sushi')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="bebestibles">
       <div class="menu-item-icon">
        ��
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">T�� Verde</h4>
        <p class="menu-item-desc">Té verde japon��s caliente</p>
        <div class="menu-item-footer"><span class="menu-item-price">$1.990</span> <button class="add-btn" onclick="openCustomization('Té Verde', 1990, 'sushi')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="bebestibles">
       <div class="menu-item-icon">
        �����
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Ramune</h4>
        <p class="menu-item-desc">Bebida japonesa sabores varios</p>
        <div class="menu-item-footer"><span class="menu-item-price">$2.990</span> <button class="add-btn" onclick="openCustomization('Ramune', 2990, 'sushi')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="postres">
       <div class="menu-item-icon">
        ���
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Mochi</h4>
        <p class="menu-item-desc">Postre japon��s de arroz (3 unidades)</p>
        <div class="menu-item-footer"><span class="menu-item-price">$3.990</span> <button class="add-btn" onclick="openCustomization('Mochi', 3990, 'sushi')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div>
   <div id="profile-burger" class="profile-view">
    <div class="profile-header">
     <div class="profile-banner burger">
      🍔
     </div><button class="back-btn" onclick="closeProfile()">←</button>
     <div class="profile-avatar">
      👨‍🍳
     </div>
    </div>
    <div class="profile-info">
     <h2 class="profile-name">Burger House</h2>
     <p class="profile-type">Hamburguesas gourmet</p>
     <div class="profile-stats">
      <div class="rating">
       <span>⭐</span><span>4.7</span>
      </div>
      <div class="delivery-time">
       <span>🕐</span><span>20-30 min</span>
      </div>
     </div>
     <div id="burger-status-banner"></div>
     <p class="profile-description">Hamburguesas gourmet con carne premium y ingredientes frescos del día.</p>
     <div class="profile-actions"><button class="favorite-btn" id="fav-btn-burger" onclick="toggleFavorite('burger')"> <span class="favorite-icon" id="fav-icon-burger">
        <svg viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg></span> <span id="fav-text-burger">Agregar a Favoritos</span> </button> <button class="share-btn" onclick="openShareModal('Burger House', 'Hamburguesas gourmet con carne premium y ingredientes frescos del día. ⭐4.7 🕐20-30 min', 'burger-house')"> <span class="share-icon">🔗</span> Compartir </button>
     </div>
     <details style="margin-top: 16px;"><summary style="cursor: pointer; font-weight: 600; color: #212529; font-size: 14px; margin-bottom: 8px;">📅 Ver horarios</summary>
      <div id="burger-schedule" style="margin-top: 12px; padding: 12px; background: #f8f9fa; border-radius: 8px;"></div>
     </details>
    </div>
    <div class="menu-section">
     <h3 class="menu-title">Menú</h3>
     <div class="category-tabs" id="burger-tabs">
      <div class="category-tab active" onclick="filterMenuCategory('burger', 'todas')">
       🍽️ Todas
      </div>
      <div class="category-tab" onclick="filterMenuCategory('burger', 'burgers')">
       �� Hamburguesas
      </div>
      <div class="category-tab" onclick="filterMenuCategory('burger', 'acompañamientos')">
       ������ Acompañamientos
      </div>
      <div class="category-tab" onclick="filterMenuCategory('burger', 'bebestibles')">
       🥤 Bebestibles
      </div>
      <div class="category-tab" onclick="filterMenuCategory('burger', 'postres')">
       🍰 Postres
      </div>
     </div>
     <div class="menu-items" id="burger-menu">
      <div class="menu-item" data-category="burgers">
       <div class="menu-item-icon">
        ����
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Clásica Burger</h4>
        <p class="menu-item-desc">Carne 100% res, lechuga, tomate, queso cheddar</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $7.990</span> <button class="add-btn" onclick="openCustomization('Cl��sica Burger', 7990, 'burger')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="burgers">
       <div class="menu-item-icon">
        🍔
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">BBQ Bacon Burger</h4>
        <p class="menu-item-desc">Bacon crujiente, salsa BBQ, cebolla crispy</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $9.990</span> <button class="add-btn" onclick="openCustomization('BBQ Bacon Burger', 9990, 'burger')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="acompañamientos">
       <div class="menu-item-icon">
        🍟
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Papas Fritas</h4>
        <p class="menu-item-desc">Papas fritas crujientes grandes</p>
        <div class="menu-item-footer"><span class="menu-item-price">$2.990</span> <button class="add-btn" onclick="openCustomization('Papas Fritas', 2990, 'burger')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="acompañamientos">
       <div class="menu-item-icon">
        🧅
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Aros de Cebolla</h4>
        <p class="menu-item-desc">Aros de cebolla apanados</p>
        <div class="menu-item-footer"><span class="menu-item-price">$3.490</span> <button class="add-btn" onclick="openCustomization('Aros de Cebolla', 3490, 'burger')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="bebestibles">
       <div class="menu-item-icon">
        🥤
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Bebida 500ml</h4>
        <p class="menu-item-desc">Coca-Cola, Sprite o Fanta</p>
        <div class="menu-item-footer"><span class="menu-item-price">$1.990</span> <button class="add-btn" onclick="openCustomization('Bebida 500ml', 1990, 'burger')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="postres">
       <div class="menu-item-icon">
        ��
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Milkshake</h4>
        <p class="menu-item-desc">Chocolate, vainilla o frutilla</p>
        <div class="menu-item-footer"><span class="menu-item-price">$4.490</span> <button class="add-btn" onclick="openCustomization('Milkshake', 4490, 'burger')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div>
   <div id="profile-healthy" class="profile-view">
    <div class="profile-header">
     <div class="profile-banner healthy">
      ���
     </div><button class="back-btn" onclick="closeProfile()">←</button>
     <div class="profile-avatar">
      👨‍🍳
     </div>
    </div>
    <div class="profile-info">
     <h2 class="profile-name">Green Life</h2>
     <p class="profile-type">Comida vegetariana</p>
     <div class="profile-stats">
      <div class="rating">
       <span>⭐</span><span>4.6</span>
      </div>
      <div class="delivery-time">
       <span>🕐</span><span>25-35 min</span>
      </div>
     </div>
     <div id="healthy-status-banner"></div>
     <p class="profile-description">Opciones saludables y deliciosas 100% vegetarianas y veganas para tu bienestar.</p>
     <div class="profile-actions"><button class="favorite-btn" id="fav-btn-healthy" onclick="toggleFavorite('healthy')"> <span class="favorite-icon" id="fav-icon-healthy">
        <svg viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
        </svg></span> <span id="fav-text-healthy">Agregar a Favoritos</span> </button> <button class="share-btn" onclick="openShareModal('Green Life', 'Opciones saludables y deliciosas 100% vegetarianas y veganas para tu bienestar. ⭐4.6 🕐25-35 min', 'green-life')"> <span class="share-icon">🔗</span> Compartir </button>
     </div>
     <details style="margin-top: 16px;"><summary style="cursor: pointer; font-weight: 600; color: #212529; font-size: 14px; margin-bottom: 8px;">📅 Ver horarios</summary>
      <div id="healthy-schedule" style="margin-top: 12px; padding: 12px; background: #f8f9fa; border-radius: 8px;"></div>
     </details>
    </div>
    <div class="menu-section">
     <h3 class="menu-title">Menú</h3>
     <div class="category-tabs" id="healthy-tabs">
      <div class="category-tab active" onclick="filterMenuCategory('healthy', 'todas')">
       🍽️ Todas
      </div>
      <div class="category-tab" onclick="filterMenuCategory('healthy', 'ensaladas')">
       🥗 Ensaladas
      </div>
      <div class="category-tab" onclick="filterMenuCategory('healthy', 'platos')">
       �� Platos
      </div>
      <div class="category-tab" onclick="filterMenuCategory('healthy', 'bebestibles')">
       ������ Bebestibles
      </div>
      <div class="category-tab" onclick="filterMenuCategory('healthy', 'postres')">
       🍰 Postres
      </div>
     </div>
     <div class="menu-items" id="healthy-menu">
      <div class="menu-item" data-category="ensaladas">
       <div class="menu-item-icon">
        🥗
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Ensalada César Vegana</h4>
        <p class="menu-item-desc">Lechuga romana, croutones, aderezo vegano</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $6.990</span> <button class="add-btn" onclick="openCustomization('Ensalada César Vegana', 6990, 'healthy')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="platos">
       <div class="menu-item-icon">
        ���
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Wrap de Falafel</h4>
        <p class="menu-item-desc">Falafel casero, hummus, vegetales frescos</p>
        <div class="menu-item-footer"><span class="menu-item-price">Desde $7.990</span> <button class="add-btn" onclick="openCustomization('Wrap de Falafel', 7990, 'healthy')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="platos">
       <div class="menu-item-icon">
        🍲
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Bowl de Quinoa</h4>
        <p class="menu-item-desc">Quinoa, garbanzos, aguacate, vegetales</p>
        <div class="menu-item-footer"><span class="menu-item-price">$8.990</span> <button class="add-btn" onclick="openCustomization('Bowl de Quinoa', 8990, 'healthy')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="bebestibles">
       <div class="menu-item-icon">
        🥤
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Smoothie Detox</h4>
        <p class="menu-item-desc">Espinaca, mango, plátano, jengibre</p>
        <div class="menu-item-footer"><span class="menu-item-price">$4.990</span> <button class="add-btn" onclick="openCustomization('Smoothie Detox', 4990, 'healthy')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="bebestibles">
       <div class="menu-item-icon">
        🧃
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Jugo Natural</h4>
        <p class="menu-item-desc">Naranja, zanahoria o mix verde</p>
        <div class="menu-item-footer"><span class="menu-item-price">$3.990</span> <button class="add-btn" onclick="openCustomization('Jugo Natural', 3990, 'healthy')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
      <div class="menu-item" data-category="postres">
       <div class="menu-item-icon">
        ����
       </div>
       <div class="menu-item-details">
        <h4 class="menu-item-name">Helado Vegano</h4>
        <p class="menu-item-desc">Base de coco, sin lácteos</p>
        <div class="menu-item-footer"><span class="menu-item-price">$4.490</span> <button class="add-btn" onclick="openCustomization('Helado Vegano', 4490, 'healthy')"><span class="add-btn-text">Agregar </span>+</button>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Modal de personalización -->
   <div id="customizationModal" class="modal-overlay">
    <div class="modal-content">
     <div class="modal-header">
      <h3 class="modal-title" id="modalItemName">Personalizar</h3><button class="close-modal-btn" onclick="closeCustomizationModal()">��</button>
     </div>
     <div class="modal-body" id="modalBody"><!-- Contenido dinámico -->
     </div>
     <div class="modal-footer"><button class="add-to-cart-btn" id="addToCartBtn" onclick="confirmAddToCart()"> <span>Agregar al pedido</span> <span id="modalTotalPrice">$0.00</span> </button>
     </div>
    </div>
   </div><!-- Cart -->
   <div id="cart" class="cart-container">
    <div class="cart-header"><span class="cart-title">Tu Pedido</span> <span class="cart-count" id="cartCount">0 items</span>
    </div>
    <div class="cart-items" id="cartItems"></div>
    <div class="cart-total"><span class="cart-total-label">Total:</span> <span class="cart-total-price" id="cartTotal">$0.00</span>
    </div><button class="clear-cart-btn" onclick="clearCart()"> 🗑️ Vaciar Carrito </button> <button class="checkout-btn" onclick="openCheckoutForm()">
     <svg class="whatsapp-icon" fill="currentColor" viewbox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z" />
     </svg> Continuar al Pedido </button>
   </div><!-- Share Modal -->
   <div id="shareModal" class="share-modal">
    <div class="share-modal-content">
     <div class="share-modal-header">
      <h3 class="share-modal-title">Compartir Perfil</h3><button class="close-modal-btn" onclick="closeShareModal()">×</button>
     </div>
     <div class="share-modal-body">
      <div class="share-link-container"><span class="share-link-text" id="shareLink">https://ejemplo.com/restaurante/pizza-bella</span> <button class="copy-link-btn" id="copyLinkBtn" onclick="copyLink()">Copiar</button>
      </div>
      <div class="share-options-title">
       Compartir en redes sociales
      </div>
      <div class="share-options-grid">
       <div class="share-option" onclick="shareToSocial('whatsapp')">
        <div class="share-option-icon whatsapp">
         💬
        </div>
        <div class="share-option-name">
         WhatsApp
        </div>
       </div>
       <div class="share-option" onclick="shareToSocial('facebook')">
        <div class="share-option-icon facebook">
         📘
        </div>
        <div class="share-option-name">
         Facebook
        </div>
       </div>
       <div class="share-option" onclick="shareToSocial('twitter')">
        <div class="share-option-icon twitter">
         🐦
        </div>
        <div class="share-option-name">
         Twitter
        </div>
       </div>
       <div class="share-option" onclick="shareToSocial('telegram')">
        <div class="share-option-icon telegram">
         ✈️
        </div>
        <div class="share-option-name">
         Telegram
        </div>
       </div>
      </div>
     </div>
    </div>
   </div><!-- Share Toast Notification -->
   <div id="shareToast" class="share-toast">
    ¡Enlace copiado! �������
   </div><!-- Checkout Form Modal -->
   <div id="checkoutModal" class="checkout-modal">
    <div class="checkout-form-container">
     <div class="checkout-header">
      <h3 class="checkout-title">Finalizar Pedido</h3><button class="close-modal-btn" onclick="closeCheckoutForm()">×</button>
     </div>
     <form id="checkoutForm" class="checkout-body" onsubmit="submitOrder(event)"><!-- Tipo de entrega -->
      <div class="form-section">
       <div class="form-section-title">
        ��� Método de Entrega
       </div>
       <div class="delivery-options">
        <div class="delivery-option" onclick="selectDeliveryType('delivery')">
         <div class="delivery-option-icon">
          🛵
         </div>
         <div class="delivery-option-name">
          Delivery
         </div>
         <div class="delivery-option-desc">
          Entrega a domicilio
         </div>
        </div>
        <div class="delivery-option" onclick="selectDeliveryType('pickup')">
         <div class="delivery-option-icon">
          🏪
         </div>
         <div class="delivery-option-name">
          Retirar
         </div>
         <div class="delivery-option-desc">
          Recoger en local
         </div>
        </div>
       </div>
      </div><!-- Datos del cliente -->
      <div class="form-section">
       <div class="form-section-title">
        ���� Tus Datos
       </div>
       <div class="form-group"><label for="customerName" class="form-label"> Nombre completo <span class="required">*</span> </label> <input type="text" id="customerName" class="form-input" placeholder="Ej: Juan Pérez" required>
        <div class="error-message">
         Por favor ingresa tu nombre
        </div>
       </div>
       <div class="form-group"><label for="customerPhone" class="form-label"> Teléfono <span class="required">*</span> </label> <input type="tel" id="customerPhone" class="form-input" placeholder="Ej: +1234567890" required>
        <div class="error-message">
         Por favor ingresa tu teléfono
        </div>
       </div>
       <div class="form-group" id="addressGroup"><label for="customerAddress" class="form-label"> Dirección de entrega <span class="required">*</span> </label> <textarea id="customerAddress" class="form-input form-textarea" placeholder="Calle, número, referencias..." required></textarea>
        <div class="error-message">
         Por favor ingresa tu dirección
        </div>
       </div>
       <div class="form-group"><label for="customerNotes" class="form-label"> Notas adicionales (opcional) </label> <textarea id="customerNotes" class="form-input form-textarea" placeholder="Instrucciones especiales, alergias, etc."></textarea>
       </div>
      </div><!-- Resumen del pedido -->
      <div class="order-summary">
       <div class="order-summary-title">
        📋 Resumen del Pedido
       </div>
       <div id="orderSummaryItems"></div>
       <div class="order-summary-total"><span>Total:</span> <span class="price" id="orderSummaryTotal">$0.00</span>
       </div>
      </div>
     </form>
     <div class="checkout-footer"><button type="submit" class="confirm-order-btn" onclick="submitOrder(event)">
       <svg class="whatsapp-icon" fill="currentColor" viewbox="0 0 24 24" style="width: 24px; height: 24px;"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z" />
       </svg> Enviar Pedido por WhatsApp </button>
     </div>
    </div>
   </div><!-- Favorites Section -->
   <section id="favoritesSection" class="favorites-section" style="display: none;">
    <h2 class="section-title">❤️ Mis Favoritos</h2>
    <div id="favoritesEmpty" class="favorites-empty">
     <div class="favorites-empty-icon">
      ❤️
     </div>
     <div class="favorites-empty-title">
      No tienes favoritos aún
     </div>
     <div class="favorites-empty-text">
      Agrega tus restaurantes favoritos para acceder rápidamente a ellos
     </div><button class="browse-restaurants-btn" onclick="navigateToSection('home')"> 🍽️ Explorar Restaurantes </button>
    </div>
    <div id="favoritesGrid" class="favorites-grid" style="display: none;"></div>
   </section><!-- Bottom Navigation -->
   <nav class="bottom-nav" id="bottomNav">
    <div class="bottom-nav-item active" onclick="navigateToSection('home')">
     <div class="bottom-nav-icon">
      <svg width="24" height="24" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z" /> <polyline points="9 22 9 12 15 12 15 22"></polyline>
      </svg>
     </div>
     <div class="bottom-nav-label">
      Inicio
     </div>
    </div>
    <div class="bottom-nav-item" onclick="navigateToSection('search')">
     <div class="bottom-nav-icon">
      <svg width="24" height="24" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle> <path d="m21 21-4.35-4.35" />
      </svg>
     </div>
     <div class="bottom-nav-label">
      Buscar
     </div>
    </div>
    <div class="bottom-nav-item" onclick="navigateToSection('cart')">
     <div class="bottom-nav-icon">
      <svg width="24" height="24" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1"></circle> <circle cx="20" cy="21" r="1"></circle> <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6" />
      </svg>
      <div class="bottom-nav-badge" id="navCartBadge" style="display: none;">
       0
      </div>
     </div>
     <div class="bottom-nav-label">
      Carrito
     </div>
    </div>
    <div class="bottom-nav-item" onclick="navigateToSection('favorites')">
     <div class="bottom-nav-icon">
      <svg width="24" height="24" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" />
      </svg>
     </div>
     <div class="bottom-nav-label">
      Favoritos
     </div>
    </div>
    <div class="bottom-nav-item" onclick="navigateToSection('profile')">
     <div class="bottom-nav-icon">
      <svg width="24" height="24" viewbox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" /> <circle cx="12" cy="7" r="4"></circle>
      </svg>
     </div>
     <div class="bottom-nav-label">
      Perfil
     </div>
    </div>
   </nav>
  </div>
  <script src="/_sdk/element_sdk.js"></script>
  <script>
    const defaultConfig = {
      app_name: 'FoodApp',
      search_placeholder: 'Buscar restaurantes o platos...',
      categories_header: 'Categorías',
      restaurants_header: 'Restaurantes Populares',
      background_color: '#ffffff',
      surface_color: '#f8f9fa',
      text_color: '#212529',
      primary_action_color: '#DC7A35',
      secondary_action_color: '#FFA500',
      font_family: '-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif',
      font_size: 16
    };

    async function onConfigChange(config) {
      const appName = config.app_name || defaultConfig.app_name;
      const searchPlaceholder = config.search_placeholder || defaultConfig.search_placeholder;
      const categoriesHeader = config.categories_header || defaultConfig.categories_header;
      const restaurantsHeader = config.restaurants_header || defaultConfig.restaurants_header;
      const customFont = config.font_family || defaultConfig.font_family;
      const baseSize = config.font_size || defaultConfig.font_size;
      const baseFontStack = 'Arial, sans-serif';
      const backgroundColor = config.background_color || defaultConfig.background_color;
      const surfaceColor = config.surface_color || defaultConfig.surface_color;
      const textColor = config.text_color || defaultConfig.text_color;
      const primaryActionColor = config.primary_action_color || defaultConfig.primary_action_color;
      const secondaryActionColor = config.secondary_action_color || defaultConfig.secondary_action_color;

      document.getElementById('appTitle').textContent = appName;
      document.getElementById('searchInput').placeholder = searchPlaceholder;
      document.getElementById('categoriesTitle').textContent = categoriesHeader;
      document.getElementById('restaurantsTitle').textContent = restaurantsHeader;

      document.getElementById('appTitle').style.fontFamily = `${customFont}, ${baseFontStack}`;
      document.getElementById('appTitle').style.fontSize = `${baseSize * 1.375}px`;
      
      const sectionTitles = document.querySelectorAll('.section-title');
      sectionTitles.forEach(title => {
        title.style.fontFamily = `${customFont}, ${baseFontStack}`;
        title.style.fontSize = `${baseSize * 1.25}px`;
        title.style.color = textColor;
      });

      const restaurantNames = document.querySelectorAll('.restaurant-name');
      restaurantNames.forEach(name => {
        name.style.fontFamily = `${customFont}, ${baseFontStack}`;
        name.style.fontSize = `${baseSize * 1.125}px`;
        name.style.color = textColor;
      });

      const bodyTexts = document.querySelectorAll('.restaurant-type, .search-input');
      bodyTexts.forEach(text => {
        text.style.fontFamily = `${customFont}, ${baseFontStack}`;
        text.style.fontSize = `${baseSize * 0.875}px`;
      });

      const categoryNames = document.querySelectorAll('.category-name');
      categoryNames.forEach(name => {
        name.style.fontFamily = `${customFont}, ${baseFontStack}`;
        name.style.fontSize = `${baseSize * 0.8125}px`;
      });

      const buttons = document.querySelectorAll('.whatsapp-btn');
      buttons.forEach(btn => {
        btn.style.fontFamily = `${customFont}, ${baseFontStack}`;
        btn.style.fontSize = `${baseSize}px`;
      });

      document.body.style.background = surfaceColor;
      document.querySelector('.app-container').style.background = backgroundColor;
      document.querySelectorAll('.search-section, .restaurant-card, .category-card').forEach(el => {
        el.style.background = backgroundColor;
      });
      document.querySelector('.categories-section').style.background = surfaceColor;
      document.querySelector('.restaurants-section').style.background = backgroundColor;

      document.querySelector('.header').style.background = primaryActionColor;
      document.querySelectorAll('.whatsapp-btn').forEach(btn => {
        btn.style.background = primaryActionColor;
      });

      document.querySelectorAll('.rating').forEach(rating => {
        rating.style.color = secondaryActionColor;
      });
    }

    function mapToCapabilities(config) {
      return {
        recolorables: [
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => {
              config.background_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ background_color: value });
              }
            }
          },
          {
            get: () => config.surface_color || defaultConfig.surface_color,
            set: (value) => {
              config.surface_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ surface_color: value });
              }
            }
          },
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => {
              config.text_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ text_color: value });
              }
            }
          },
          {
            get: () => config.primary_action_color || defaultConfig.primary_action_color,
            set: (value) => {
              config.primary_action_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ primary_action_color: value });
              }
            }
          },
          {
            get: () => config.secondary_action_color || defaultConfig.secondary_action_color,
            set: (value) => {
              config.secondary_action_color = value;
              if (window.elementSdk) {
                window.elementSdk.setConfig({ secondary_action_color: value });
              }
            }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (value) => {
            config.font_family = value;
            if (window.elementSdk) {
              window.elementSdk.setConfig({ font_family: value });
            }
          }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (value) => {
            config.font_size = value;
            if (window.elementSdk) {
              window.elementSdk.setConfig({ font_size: value });
            }
          }
        }
      };
    }

    function mapToEditPanelValues(config) {
      return new Map([
        ['app_name', config.app_name || defaultConfig.app_name],
        ['search_placeholder', config.search_placeholder || defaultConfig.search_placeholder],
        ['categories_header', config.categories_header || defaultConfig.categories_header],
        ['restaurants_header', config.restaurants_header || defaultConfig.restaurants_header]
      ]);
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }

    // Opciones de personalización por tipo de comida
    const customizationOptions = {
      pizza: {
        sizes: [
          { name: 'Pequeña', price: 0 },
          { name: 'Mediana', price: 2000 },
          { name: 'Grande', price: 4000 },
          { name: 'Familiar', price: 7000 }
        ],
        extras: [
          { name: 'Extra queso', price: 1500 },
          { name: 'Aceitunas', price: 1000 },
          { name: 'Champiñones', price: 1000 },
          { name: 'Jalapeños', price: 800 },
          { name: 'Orilla de queso', price: 2000 }
        ]
      },
      sushi: {
        sizes: [
          { name: '12 piezas', price: 0 },
          { name: '18 piezas', price: 3500 },
          { name: '24 piezas', price: 7000 }
        ],
        extras: [
          { name: 'Salsa de soya extra', price: 400 },
          { name: 'Wasabi extra', price: 400 },
          { name: 'Jengibre encurtido', price: 800 },
          { name: 'Aguacate extra', price: 1500 },
          { name: 'Salmón extra', price: 2500 }
        ]
      },
      burger: {
        sizes: [
          { name: 'Individual', price: 0 },
          { name: 'Doble carne', price: 3000 },
          { name: 'Triple carne', price: 5000 }
        ],
        extras: [
          { name: 'Queso extra', price: 1000 },
          { name: 'Bacon', price: 1500 },
          { name: 'Aguacate', price: 1500 },
          { name: 'Huevo frito', price: 1000 },
          { name: 'Aros de cebolla', price: 2000 }
        ]
      },
      healthy: {
        sizes: [
          { name: 'Regular', price: 0 },
          { name: 'Grande', price: 2000 }
        ],
        extras: [
          { name: 'Aguacate', price: 1500 },
          { name: 'Quinoa', price: 1500 },
          { name: 'Tofu', price: 2000 },
          { name: 'Semillas mixtas', price: 1000 },
          { name: 'Proteína extra', price: 2500 }
        ]
      }
    };

    // Cart functionality
    let cart = [];
    let currentRestaurant = '';
    let currentCustomization = {
      itemName: '',
      basePrice: 0,
      category: '',
      icon: '',
      selectedSize: null,
      selectedExtras: []
    };

    function openProfile(restaurantId) {
      currentRestaurant = restaurantId;
      document.getElementById(`profile-${restaurantId}`).classList.add('active');
      // Don't clear cart when opening profile
      updateCart();

      // Update status and schedule
      const status = getRestaurantStatus(restaurantId);
      const statusBanner = document.getElementById(`${restaurantId}-status-banner`);
      const scheduleDiv = document.getElementById(`${restaurantId}-schedule`);
      
      if (statusBanner) {
        statusBanner.innerHTML = `
          <div class="restaurant-status ${status.isOpen ? 'open' : 'closed'}">
            ${status.isOpen ? '����' : '🔴'} ${status.message}
          </div>
        `;
      }
      
      if (scheduleDiv) {
        scheduleDiv.innerHTML = formatSchedule(restaurantId);
      }

      // Disable add buttons if closed
      updateMenuAvailability(restaurantId, status.isOpen);
    }

    function updateMenuAvailability(restaurantId, isOpen) {
      const menuSection = document.querySelector(`#profile-${restaurantId} .menu-section`);
      if (!menuSection) return;

      const addButtons = menuSection.querySelectorAll('.add-btn');
      
      addButtons.forEach(btn => {
        if (!isOpen) {
          btn.disabled = true;
          btn.style.background = '#e9ecef';
          btn.style.color = '#6c757d';
          btn.style.cursor = 'not-allowed';
          btn.innerHTML = 'Cerrado';
        } else {
          btn.disabled = false;
          btn.style.background = '#25D366';
          btn.style.color = 'white';
          btn.style.cursor = 'pointer';
          btn.innerHTML = '<span class="add-btn-text">Agregar </span>+';
        }
      });
    }

    function closeProfile() {
      document.querySelectorAll('.profile-view').forEach(view => {
        view.classList.remove('active');
      });
      currentRestaurant = '';
      // Don't clear cart when closing profile
      updateCart();
    }

    function openCustomization(itemName, basePrice, category) {
      // Check if restaurant is open
      const status = getRestaurantStatus(currentRestaurant);
      if (!status.isOpen) {
        // Show inline message instead of alert
        const messageDiv = document.createElement('div');
        messageDiv.style.cssText = `
          position: fixed;
          top: 50%;
          left: 50%;
          transform: translate(-50%, -50%);
          background: white;
          padding: 24px;
          border-radius: 16px;
          box-shadow: 0 8px 32px rgba(0,0,0,0.3);
          z-index: 1000;
          text-align: center;
          max-width: 300px;
        `;
        messageDiv.innerHTML = `
          <div style="font-size: 48px; margin-bottom: 12px;">🔒</div>
          <div style="font-size: 16px; font-weight: 700; color: #721c24; margin-bottom: 8px;">Restaurante Cerrado</div>
          <div style="font-size: 14px; color: #495057; margin-bottom: 16px;">${status.message}</div>
          <button onclick="this.parentElement.remove()" style="background: #25D366; color: white; border: none; padding: 10px 20px; border-radius: 8px; font-weight: 600; cursor: pointer;">Entendido</button>
        `;
        document.body.appendChild(messageDiv);
        setTimeout(() => messageDiv.remove(), 5000);
        return;
      }

      // Get icon from menu item
      const menuItems = document.querySelectorAll(`#profile-${currentRestaurant} .menu-item`);
      let itemIcon = '🍽️';
      menuItems.forEach(item => {
        const name = item.querySelector('.menu-item-name');
        if (name && name.textContent.trim() === itemName) {
          const iconElement = item.querySelector('.menu-item-icon');
          if (iconElement) {
            itemIcon = iconElement.textContent.trim();
          }
        }
      });

      currentCustomization = {
        itemName: itemName,
        basePrice: basePrice,
        category: category,
        icon: itemIcon,
        selectedSize: null,
        selectedExtras: []
      };

      const options = customizationOptions[category];
      const modal = document.getElementById('customizationModal');
      const modalBody = document.getElementById('modalBody');
      const modalTitle = document.getElementById('modalItemName');

      modalTitle.textContent = itemName;

      let modalContent = `
        <div class="option-section">
          <div class="option-section-title">
            Tamaño <span class="option-required">*Requerido</span>
          </div>
          <div class="size-options">
            ${options.sizes.map((size, index) => `
              <div class="size-option" onclick="selectSize(${index})">
                <div class="size-option-name">${size.name}</div>
                <div class="size-option-price">${size.price > 0 ? '+$' + size.price.toLocaleString('es-CL') : 'Incluido'}</div>
              </div>
            `).join('')}
          </div>
        </div>

        <div class="option-section">
          <div class="option-section-title">Agregados (Opcional)</div>
          <div class="extras-options">
            ${options.extras.map((extra, index) => `
              <div class="extra-option" onclick="toggleExtra(${index})">
                <div class="extra-option-info">
                  <div class="extra-checkbox"></div>
                  <div class="extra-option-name">${extra.name}</div>
                </div>
                <div class="extra-option-price">+$${extra.price.toLocaleString('es-CL')}</div>
              </div>
            `).join('')}
          </div>
        </div>
      `;

      modalBody.innerHTML = modalContent;
      modal.classList.add('active');
      updateModalPrice();
    }

    function closeCustomizationModal() {
      document.getElementById('customizationModal').classList.remove('active');
      currentCustomization = {
        itemName: '',
        basePrice: 0,
        category: '',
        selectedSize: null,
        selectedExtras: []
      };
    }

    function selectSize(sizeIndex) {
      currentCustomization.selectedSize = sizeIndex;
      
      const sizeOptions = document.querySelectorAll('.size-option');
      sizeOptions.forEach((option, index) => {
        if (index === sizeIndex) {
          option.classList.add('selected');
        } else {
          option.classList.remove('selected');
        }
      });

      updateModalPrice();
    }

    function toggleExtra(extraIndex) {
      const extraOptions = document.querySelectorAll('.extra-option');
      const selectedIndex = currentCustomization.selectedExtras.indexOf(extraIndex);

      if (selectedIndex > -1) {
        currentCustomization.selectedExtras.splice(selectedIndex, 1);
        extraOptions[extraIndex].classList.remove('selected');
        extraOptions[extraIndex].querySelector('.extra-checkbox').textContent = '';
      } else {
        currentCustomization.selectedExtras.push(extraIndex);
        extraOptions[extraIndex].classList.add('selected');
        extraOptions[extraIndex].querySelector('.extra-checkbox').textContent = '✓';
      }

      updateModalPrice();
    }

    function updateModalPrice() {
      const addBtn = document.getElementById('addToCartBtn');
      const modalPrice = document.getElementById('modalTotalPrice');
      
      let totalPrice = currentCustomization.basePrice;

      // Agregar precio del tamaño
      if (currentCustomization.selectedSize !== null) {
        const options = customizationOptions[currentCustomization.category];
        totalPrice += options.sizes[currentCustomization.selectedSize].price;
      }

      // Agregar precios de extras
      const options = customizationOptions[currentCustomization.category];
      currentCustomization.selectedExtras.forEach(extraIndex => {
        totalPrice += options.extras[extraIndex].price;
      });

      modalPrice.textContent = `$${totalPrice.toLocaleString('es-CL')}`;

      // Habilitar/deshabilitar botón según si se seleccionó tamaño
      if (currentCustomization.selectedSize !== null) {
        addBtn.disabled = false;
      } else {
        addBtn.disabled = true;
      }
    }

    function confirmAddToCart() {
      if (currentCustomization.selectedSize === null) return;

      const options = customizationOptions[currentCustomization.category];
      const size = options.sizes[currentCustomization.selectedSize];
      
      let itemDescription = `${currentCustomization.itemName} (${size.name})`;
      
      if (currentCustomization.selectedExtras.length > 0) {
        const extrasText = currentCustomization.selectedExtras
          .map(index => options.extras[index].name)
          .join(', ');
        itemDescription += ` + ${extrasText}`;
      }

      let totalPrice = currentCustomization.basePrice + size.price;
      currentCustomization.selectedExtras.forEach(extraIndex => {
        totalPrice += options.extras[extraIndex].price;
      });

      addToCart(itemDescription, totalPrice, currentCustomization.icon);
      closeCustomizationModal();
    }

    function addToCart(itemName, price, icon = '🍽️') {
      // Check if cart has items from a different restaurant
      if (cart.length > 0 && cart[0].restaurant !== currentRestaurant) {
        const restaurantNames = {
          'pizza': 'Pizza Bella',
          'sushi': 'Sushi Master',
          'burger': 'Burger House',
          'healthy': 'Green Life'
        };
        
        const currentRestaurantName = restaurantNames[cart[0].restaurant] || 'otro restaurante';
        const newRestaurantName = restaurantNames[currentRestaurant] || 'este restaurante';
        
        // Show confirmation modal
        const confirmModal = document.createElement('div');
        confirmModal.style.cssText = `
          position: fixed;
          top: 0;
          left: 0;
          right: 0;
          bottom: 0;
          background: rgba(0, 0, 0, 0.7);
          z-index: 1000;
          display: flex;
          align-items: center;
          justify-content: center;
          padding: 20px;
        `;
        
        confirmModal.innerHTML = `
          <div style="background: white; border-radius: 16px; padding: 24px; max-width: 350px; text-align: center;">
            <div style="font-size: 48px; margin-bottom: 12px;">⚠️</div>
            <div style="font-size: 18px; font-weight: 700; color: #212529; margin-bottom: 12px;">¿Cambiar de restaurante?</div>
            <div style="font-size: 14px; color: #495057; line-height: 1.5; margin-bottom: 20px;">
              Tu carrito tiene productos de <strong>${currentRestaurantName}</strong>. 
              Si continúas, se vaciarán estos productos y comenzarás un pedido nuevo en <strong>${newRestaurantName}</strong>.
            </div>
            <div style="display: flex; gap: 12px;">
              <button id="cancelChangeRestaurant" style="flex: 1; background: #e9ecef; color: #495057; border: none; padding: 12px; border-radius: 10px; font-weight: 600; cursor: pointer; font-family: inherit;">
                Cancelar
              </button>
              <button id="confirmChangeRestaurant" style="flex: 1; background: #DC3545; color: white; border: none; padding: 12px; border-radius: 10px; font-weight: 600; cursor: pointer; font-family: inherit;">
                Vaciar y Continuar
              </button>
            </div>
          </div>
        `;
        
        document.body.appendChild(confirmModal);
        
        document.getElementById('cancelChangeRestaurant').onclick = () => {
          confirmModal.remove();
        };
        
        document.getElementById('confirmChangeRestaurant').onclick = () => {
          // Clear cart and add new item
          cart = [];
          const existingItem = cart.find(item => item.name === itemName);
          
          if (existingItem) {
            existingItem.quantity += 1;
          } else {
            cart.push({
              name: itemName,
              price: price,
              quantity: 1,
              icon: icon,
              restaurant: currentRestaurant
            });
          }
          
          updateCart();
          confirmModal.remove();
        };
        
        return;
      }
      
      const existingItem = cart.find(item => item.name === itemName);
      
      if (existingItem) {
        existingItem.quantity += 1;
      } else {
        cart.push({
          name: itemName,
          price: price,
          quantity: 1,
          icon: icon,
          restaurant: currentRestaurant
        });
      }
      
      updateCart();
    }

    function removeFromCart(itemName) {
      const existingItem = cart.find(item => item.name === itemName);
      
      if (existingItem) {
        if (existingItem.quantity > 1) {
          existingItem.quantity -= 1;
        } else {
          cart = cart.filter(item => item.name !== itemName);
        }
      }
      
      updateCart();
    }

    function updateCart() {
      const cartContainer = document.getElementById('cart');
      const cartItems = document.getElementById('cartItems');
      const cartCount = document.getElementById('cartCount');
      const cartTotal = document.getElementById('cartTotal');
      
      if (cart.length === 0) {
        cartContainer.classList.remove('active');
        updateNavBadge();
        return;
      }
      
      cartContainer.classList.add('active');
      
      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      const totalPrice = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
      
      cartCount.textContent = `${totalItems} ${totalItems === 1 ? 'item' : 'items'}`;
      cartTotal.textContent = `$${totalPrice.toLocaleString('es-CL')}`;
      
      cartItems.innerHTML = cart.map(item => `
        <div class="cart-item">
          <span class="cart-item-name">${item.name}</span>
          <div class="cart-item-controls">
            <button class="cart-btn" onclick="removeFromCart('${item.name}')">−</button>
            <span class="cart-item-qty">${item.quantity}</span>
            <button class="cart-btn" onclick="addToCart('${item.name}', ${item.price})">+</button>
            <span class="cart-item-price">$${(item.price * item.quantity).toLocaleString('es-CL')}</span>
          </div>
        </div>
      `).join('');
      
      updateNavBadge();
    }

    function clearCart() {
      // Show confirmation modal
      const confirmModal = document.createElement('div');
      confirmModal.style.cssText = `
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: rgba(0, 0, 0, 0.7);
        z-index: 1000;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 20px;
      `;
      
      confirmModal.innerHTML = `
        <div style="background: white; border-radius: 16px; padding: 24px; max-width: 350px; text-align: center;">
          <div style="font-size: 48px; margin-bottom: 12px;">🗑️</div>
          <div style="font-size: 18px; font-weight: 700; color: #212529; margin-bottom: 12px;">¿Vaciar el carrito?</div>
          <div style="font-size: 14px; color: #495057; line-height: 1.5; margin-bottom: 20px;">
            Se eliminarán todos los productos de tu pedido. Esta acción no se puede deshacer.
          </div>
          <div style="display: flex; gap: 12px;">
            <button id="cancelClearCart" style="flex: 1; background: #e9ecef; color: #495057; border: none; padding: 12px; border-radius: 10px; font-weight: 600; cursor: pointer; font-family: inherit;">
              Cancelar
            </button>
            <button id="confirmClearCart" style="flex: 1; background: #DC3545; color: white; border: none; padding: 12px; border-radius: 10px; font-weight: 600; cursor: pointer; font-family: inherit;">
              Vaciar Carrito
            </button>
          </div>
        </div>
      `;
      
      document.body.appendChild(confirmModal);
      
      document.getElementById('cancelClearCart').onclick = () => {
        confirmModal.remove();
      };
      
      document.getElementById('confirmClearCart').onclick = () => {
        cart = [];
        updateCart();
        confirmModal.remove();
        
        // Show success toast
        const toast = document.createElement('div');
        toast.style.cssText = `
          position: fixed;
          bottom: 100px;
          left: 50%;
          transform: translateX(-50%);
          background: #212529;
          color: white;
          padding: 12px 20px;
          border-radius: 8px;
          font-size: 14px;
          font-weight: 600;
          z-index: 1001;
          display: flex;
          align-items: center;
          gap: 8px;
        `;
        toast.innerHTML = '✓ Carrito vaciado';
        document.body.appendChild(toast);
        
        setTimeout(() => toast.remove(), 2000);
      };
    }

    // Checkout Form
    let selectedDeliveryType = null;
    const DELIVERY_COST = 2500; // Costo de delivery en pesos chilenos

    function openCheckoutForm() {
      if (cart.length === 0) return;
      
      const modal = document.getElementById('checkoutModal');
      modal.classList.add('active');
      
      // Reset form
      document.getElementById('checkoutForm').reset();
      selectedDeliveryType = null;
      document.querySelectorAll('.delivery-option').forEach(opt => opt.classList.remove('selected'));
      
      // Update order summary
      updateOrderSummary();
    }

    function closeCheckoutForm() {
      document.getElementById('checkoutModal').classList.remove('active');
    }

    function selectDeliveryType(type) {
      selectedDeliveryType = type;
      
      const deliveryOptions = document.querySelectorAll('.delivery-option');
      deliveryOptions.forEach((option, index) => {
        if ((type === 'delivery' && index === 0) || (type === 'pickup' && index === 1)) {
          option.classList.add('selected');
        } else {
          option.classList.remove('selected');
        }
      });

      // Show/hide address field
      const addressGroup = document.getElementById('addressGroup');
      const addressInput = document.getElementById('customerAddress');
      const addressLabel = addressGroup.querySelector('.form-label');
      
      if (type === 'pickup') {
        addressGroup.style.display = 'none';
        addressInput.required = false;
      } else {
        addressGroup.style.display = 'block';
        addressInput.required = true;
      }
      
      // Update order summary with delivery cost
      updateOrderSummary();
    }

    function updateOrderSummary() {
      const summaryItems = document.getElementById('orderSummaryItems');
      const summaryTotal = document.getElementById('orderSummaryTotal');
      
      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
      const deliveryCost = selectedDeliveryType === 'delivery' ? DELIVERY_COST : 0;
      const total = subtotal + deliveryCost;
      
      let summaryHTML = cart.map(item => `
        <div class="order-summary-item">
          <div class="order-summary-item-icon ${item.restaurant || ''}">${item.icon || '🍽️'}</div>
          <div class="order-summary-item-details">
            <div class="order-summary-item-name">${item.name} x${item.quantity}</div>
          </div>
          <div class="order-summary-item-price">$${(item.price * item.quantity).toLocaleString('es-CL')}</div>
        </div>
      `).join('');
      
      if (selectedDeliveryType === 'delivery') {
        summaryHTML += `
          <div class="order-summary-item">
            <div class="order-summary-item-icon" style="background: #25D366;">🛵</div>
            <div class="order-summary-item-details">
              <div class="order-summary-item-name">Costo de Delivery</div>
            </div>
            <div class="order-summary-item-price">$${DELIVERY_COST.toLocaleString('es-CL')}</div>
          </div>
        `;
      }
      
      summaryItems.innerHTML = summaryHTML;
      summaryTotal.textContent = `$${total.toLocaleString('es-CL')}`;
    }

    function filterMenuCategory(restaurant, category) {
      const menuContainer = document.getElementById(`${restaurant}-menu`);
      const tabs = document.getElementById(`${restaurant}-tabs`).querySelectorAll('.category-tab');
      const items = menuContainer.querySelectorAll('.menu-item');
      
      // Update active tab
      tabs.forEach(tab => {
        tab.classList.remove('active');
        const tabText = tab.textContent.trim().toLowerCase();
        if ((category === 'todas' && tabText.includes('todas')) ||
            (category !== 'todas' && tabText.includes(category.toLowerCase()))) {
          tab.classList.add('active');
        }
      });
      
      // Filter items
      items.forEach(item => {
        const itemCategory = item.getAttribute('data-category');
        if (category === 'todas' || itemCategory === category) {
          item.style.display = 'flex';
        } else {
          item.style.display = 'none';
        }
      });
    }

    function submitOrder(event) {
      event.preventDefault();
      
      // Validate delivery type
      if (!selectedDeliveryType) {
        const firstOption = document.querySelector('.delivery-option');
        firstOption.scrollIntoView({ behavior: 'smooth', block: 'center' });
        
        // Show temporary error message
        const deliverySection = document.querySelector('.form-section');
        const existingError = deliverySection.querySelector('.error-message');
        if (!existingError) {
          const errorMsg = document.createElement('div');
          errorMsg.className = 'error-message';
          errorMsg.style.display = 'block';
          errorMsg.style.marginTop = '8px';
          errorMsg.textContent = 'Por favor selecciona un método de entrega';
          deliverySection.appendChild(errorMsg);
          
          setTimeout(() => errorMsg.remove(), 3000);
        }
        return;
      }
      
      // Get form data
      const name = document.getElementById('customerName').value.trim();
      const phone = document.getElementById('customerPhone').value.trim();
      const address = document.getElementById('customerAddress').value.trim();
      const notes = document.getElementById('customerNotes').value.trim();
      
      // Validate required fields
      if (!name || !phone) {
        return;
      }
      
      if (selectedDeliveryType === 'delivery' && !address) {
        return;
      }
      
      // Build WhatsApp message
      const restaurantNames = {
        'pizza': 'Pizza Bella',
        'sushi': 'Sushi Master',
        'burger': 'Burger House',
        'healthy': 'Green Life'
      };
      
      const restaurantName = restaurantNames[currentRestaurant] || 'Restaurante';
      const deliveryTypeText = selectedDeliveryType === 'delivery' ? '🛵 Delivery' : '🏪 Retiro en local';
      
      let orderMessage = `*Nuevo Pedido - ${restaurantName}*%0A%0A`;
      orderMessage += `*${deliveryTypeText}*%0A%0A`;
      orderMessage += `*📋 Pedido:*%0A`;
      
      cart.forEach(item => {
        orderMessage += `��� ${item.name} x${item.quantity} - $${(item.price * item.quantity).toLocaleString('es-CL')}%0A`;
      });
      
      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.quantity), 0);
      orderMessage += `%0ASubtotal: $${subtotal.toLocaleString('es-CL')}%0A`;
      
      if (selectedDeliveryType === 'delivery') {
        orderMessage += `Delivery: $${DELIVERY_COST.toLocaleString('es-CL')}%0A`;
      }
      
      const total = subtotal + (selectedDeliveryType === 'delivery' ? DELIVERY_COST : 0);
      orderMessage += `%0A*Total: $${total.toLocaleString('es-CL')}*%0A%0A`;
      
      orderMessage += `*����� Cliente:*%0A`;
      orderMessage += `Nombre: ${name}%0A`;
      orderMessage += `Teléfono: ${phone}%0A`;
      
      if (selectedDeliveryType === 'delivery' && address) {
        orderMessage += `Dirección: ${address}%0A`;
      }
      
      if (notes) {
        orderMessage += `%0A*📝 Notas:*%0A${notes}`;
      }
      
      const whatsappUrl = `https://wa.me/?text=${orderMessage}`;
      window.open(whatsappUrl, '_blank', 'noopener noreferrer');
      
      // Close modal and reset
      closeCheckoutForm();
      cart = [];
      updateCart();
    }

    // Share Restaurant Profile
    let currentShareData = {
      name: '',
      description: '',
      slug: '',
      url: ''
    };

    function openShareModal(restaurantName, description, slug) {
      const baseUrl = window.location.origin + window.location.pathname;
      const profileUrl = `${baseUrl}#restaurante/${slug}`;
      
      currentShareData = {
        name: restaurantName,
        description: description,
        slug: slug,
        url: profileUrl
      };

      document.getElementById('shareLink').textContent = profileUrl;
      document.getElementById('shareModal').classList.add('active');
      
      // Reset copy button
      const copyBtn = document.getElementById('copyLinkBtn');
      copyBtn.textContent = 'Copiar';
      copyBtn.classList.remove('copied');
    }

    function closeShareModal() {
      document.getElementById('shareModal').classList.remove('active');
    }

    function copyLink() {
      const link = currentShareData.url;
      const copyBtn = document.getElementById('copyLinkBtn');
      
      // Copy to clipboard
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(link).then(() => {
          showCopySuccess(copyBtn);
        }).catch(() => {
          fallbackCopyText(link, copyBtn);
        });
      } else {
        fallbackCopyText(link, copyBtn);
      }
    }

    function fallbackCopyText(text, button) {
      const textArea = document.createElement('textarea');
      textArea.value = text;
      textArea.style.position = 'fixed';
      textArea.style.left = '-999999px';
      document.body.appendChild(textArea);
      textArea.select();
      
      try {
        document.execCommand('copy');
        showCopySuccess(button);
      } catch (err) {
        console.error('Error al copiar:', err);
      }
      
      document.body.removeChild(textArea);
    }

    function showCopySuccess(button) {
      button.textContent = '✓ Copiado';
      button.classList.add('copied');
      
      // Show toast
      const toast = document.getElementById('shareToast');
      toast.classList.add('show');
      
      setTimeout(() => {
        toast.classList.remove('show');
      }, 2000);
      
      setTimeout(() => {
        button.textContent = 'Copiar';
        button.classList.remove('copied');
      }, 3000);
    }

    function shareToSocial(platform) {
      const { name, description, url } = currentShareData;
      const text = `🍽️ ${name} - ${description}`;
      const encodedText = encodeURIComponent(text);
      const encodedUrl = encodeURIComponent(url);
      
      let shareUrl = '';
      
      switch(platform) {
        case 'whatsapp':
          shareUrl = `https://wa.me/?text=${encodedText}%0A%0A${encodedUrl}`;
          break;
        case 'facebook':
          shareUrl = `https://www.facebook.com/sharer/sharer.php?u=${encodedUrl}&quote=${encodedText}`;
          break;
        case 'twitter':
          shareUrl = `https://twitter.com/intent/tweet?text=${encodedText}&url=${encodedUrl}`;
          break;
        case 'telegram':
          shareUrl = `https://t.me/share/url?url=${encodedUrl}&text=${encodedText}`;
          break;
      }
      
      if (shareUrl) {
        window.open(shareUrl, '_blank', 'noopener noreferrer,width=600,height=400');
      }
    }

    // Carousel functionality
    let currentCarouselIndex = 0;
    const carouselTrack = document.getElementById('carouselTrack');
    const carouselItems = document.querySelectorAll('.carousel-item');
    const totalItems = carouselItems.length;
    
    // Calculate items visible at once
    function getVisibleItems() {
      const trackWidth = carouselTrack.clientWidth;
      const itemWidth = 280 + 16; // item width + gap
      return Math.floor(trackWidth / itemWidth);
    }

    function scrollCarousel(direction) {
      const visibleItems = getVisibleItems();
      const maxIndex = Math.ceil(totalItems / visibleItems) - 1;
      
      if (direction === 'next') {
        currentCarouselIndex = Math.min(currentCarouselIndex + 1, maxIndex);
      } else {
        currentCarouselIndex = Math.max(currentCarouselIndex - 1, 0);
      }
      
      updateCarousel();
    }

    function goToSlide(index) {
      currentCarouselIndex = index;
      updateCarousel();
    }

    function updateCarousel() {
      const visibleItems = getVisibleItems();
      const itemWidth = 280 + 16; // item width + gap
      const scrollAmount = currentCarouselIndex * (itemWidth * visibleItems);
      
      carouselTrack.scrollTo({
        left: scrollAmount,
        behavior: 'smooth'
      });
      
      // Update dots
      const dots = document.querySelectorAll('.carousel-dot');
      dots.forEach((dot, index) => {
        dot.classList.toggle('active', index === currentCarouselIndex);
      });
      
      // Update button states
      const maxIndex = Math.ceil(totalItems / visibleItems) - 1;
      document.getElementById('carouselPrev').disabled = currentCarouselIndex === 0;
      document.getElementById('carouselNext').disabled = currentCarouselIndex >= maxIndex;
    }

    // Auto-scroll carousel
    let carouselAutoScroll;
    
    function startCarouselAutoScroll() {
      carouselAutoScroll = setInterval(() => {
        const visibleItems = getVisibleItems();
        const maxIndex = Math.ceil(totalItems / visibleItems) - 1;
        
        if (currentCarouselIndex >= maxIndex) {
          currentCarouselIndex = 0;
        } else {
          currentCarouselIndex++;
        }
        
        updateCarousel();
      }, 5000); // Auto-scroll every 5 seconds
    }

    function stopCarouselAutoScroll() {
      clearInterval(carouselAutoScroll);
    }

    // Hide loading skeleton when page is ready
    window.addEventListener('load', () => {
      setTimeout(() => {
        const loadingOverlay = document.getElementById('loadingOverlay');
        if (loadingOverlay) {
          loadingOverlay.classList.add('hidden');
          setTimeout(() => {
            loadingOverlay.style.display = 'none';
          }, 400);
        }
      }, 800); // Small delay to show the skeleton animation
    });

    // Initialize carousel
    document.addEventListener('DOMContentLoaded', () => {
      updateCarousel();
      startCarouselAutoScroll();
      
      // Pause auto-scroll on hover
      carouselTrack.addEventListener('mouseenter', stopCarouselAutoScroll);
      carouselTrack.addEventListener('mouseleave', startCarouselAutoScroll);
      
      // Update on window resize
      window.addEventListener('resize', updateCarousel);

      // Update restaurant statuses every minute
      updateAllRestaurantStatuses();
      setInterval(updateAllRestaurantStatuses, 60000);
    });

    function updateAllRestaurantStatuses() {
      const restaurants = ['pizza', 'sushi', 'burger', 'healthy'];
      restaurants.forEach(restaurantId => {
        const status = getRestaurantStatus(restaurantId);
        
        // Update status in main cards
        const cardStatus = document.getElementById(`${restaurantId}-card-status`);
        if (cardStatus) {
          cardStatus.className = `restaurant-status ${status.isOpen ? 'open' : 'closed'}`;
          cardStatus.textContent = `${status.isOpen ? '🟢' : '🔴'} ${status.isOpen ? 'Abierto' : 'Cerrado'}`;
        }
        
        // Update status in profile if it's visible
        const statusBanner = document.getElementById(`${restaurantId}-status-banner`);
        if (statusBanner) {
          statusBanner.innerHTML = `
            <div class="restaurant-status ${status.isOpen ? 'open' : 'closed'}">
              ${status.isOpen ? '🟢' : '🔴'} ${status.message}
            </div>
          `;
        }

        // Update menu availability if profile is active
        const profile = document.getElementById(`profile-${restaurantId}`);
        if (profile && profile.classList.contains('active')) {
          updateMenuAvailability(restaurantId, status.isOpen);
        }
      });
    }

    // Open profile and scroll to specific item
    function openProfileAndItem(restaurantId, itemName) {
      openProfile(restaurantId);
      
      // Wait for profile to open then scroll to item
      setTimeout(() => {
        const menuItems = document.querySelectorAll(`#profile-${restaurantId} .menu-item`);
        menuItems.forEach(item => {
          const name = item.querySelector('.menu-item-name');
          if (name && name.textContent.trim() === itemName) {
            item.scrollIntoView({ behavior: 'smooth', block: 'center' });
            
            // Highlight the item briefly
            item.style.background = '#f0fdf4';
            item.style.borderColor = '#25D366';
            setTimeout(() => {
              item.style.background = '';
              item.style.borderColor = '';
            }, 2000);
          }
        });
      }, 300);
    }

    // Restaurant schedules (Chile timezone)
    const restaurantSchedules = {
      pizza: {
        name: 'Pizza Bella',
        schedule: {
          monday: { open: '00:00', close: '23:59' },
          tuesday: { open: '00:00', close: '23:59' },
          wednesday: { open: '00:00', close: '23:59' },
          thursday: { open: '00:00', close: '23:59' },
          friday: { open: '00:00', close: '23:59' },
          saturday: { open: '00:00', close: '23:59' },
          sunday: { open: '00:00', close: '23:59' }
        }
      },
      sushi: {
        name: 'Sushi Master',
        schedule: {
          monday: { open: '00:00', close: '23:59' },
          tuesday: { open: '00:00', close: '23:59' },
          wednesday: { open: '00:00', close: '23:59' },
          thursday: { open: '00:00', close: '23:59' },
          friday: { open: '00:00', close: '23:59' },
          saturday: { open: '00:00', close: '23:59' },
          sunday: { open: '00:00', close: '23:59' }
        }
      },
      burger: {
        name: 'Burger House',
        schedule: {
          monday: { open: '11:00', close: '23:00' },
          tuesday: { open: '11:00', close: '23:00' },
          wednesday: { open: '11:00', close: '23:00' },
          thursday: { open: '11:00', close: '23:00' },
          friday: { open: '11:00', close: '02:00' },
          saturday: { open: '11:00', close: '02:00' },
          sunday: { open: '11:00', close: '23:00' }
        }
      },
      healthy: {
        name: 'Green Life',
        schedule: {
          monday: { open: '09:00', close: '20:00' },
          tuesday: { open: '09:00', close: '20:00' },
          wednesday: { open: '09:00', close: '20:00' },
          thursday: { open: '09:00', close: '20:00' },
          friday: { open: '09:00', close: '20:00' },
          saturday: { open: '10:00', close: '18:00' },
          sunday: { open: '10:00', close: '18:00' }
        }
      }
    };

    function getChileTime() {
      // Chile timezone (UTC-3 or UTC-4 depending on DST)
      const now = new Date();
      const chileTime = new Date(now.toLocaleString('en-US', { timeZone: 'America/Santiago' }));
      return chileTime;
    }

    function isRestaurantOpen(restaurantId) {
      const schedule = restaurantSchedules[restaurantId];
      if (!schedule) return false;

      const chileTime = getChileTime();
      const dayNames = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];
      const currentDay = dayNames[chileTime.getDay()];
      const daySchedule = schedule.schedule[currentDay];

      // Restaurant closed this day
      if (!daySchedule) return false;

      const currentHour = chileTime.getHours();
      const currentMinute = chileTime.getMinutes();
      const currentTimeInMinutes = currentHour * 60 + currentMinute;

      const [openHour, openMinute] = daySchedule.open.split(':').map(Number);
      const openTimeInMinutes = openHour * 60 + openMinute;

      let [closeHour, closeMinute] = daySchedule.close.split(':').map(Number);
      let closeTimeInMinutes = closeHour * 60 + closeMinute;

      // Handle closing times past midnight (e.g., 01:00, 02:00)
      if (closeHour < openHour) {
        closeTimeInMinutes += 24 * 60;
        // If current time is past midnight, add 24 hours
        if (currentHour < openHour) {
          const adjustedTimeInMinutes = currentTimeInMinutes + 24 * 60;
          return adjustedTimeInMinutes >= openTimeInMinutes && adjustedTimeInMinutes < closeTimeInMinutes;
        }
      }

      return currentTimeInMinutes >= openTimeInMinutes && currentTimeInMinutes < closeTimeInMinutes;
    }

    function getRestaurantStatus(restaurantId) {
      const schedule = restaurantSchedules[restaurantId];
      if (!schedule) return { isOpen: false, message: 'Horario no disponible' };

      const chileTime = getChileTime();
      const dayNames = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];
      const currentDay = dayNames[chileTime.getDay()];
      const daySchedule = schedule.schedule[currentDay];

      if (!daySchedule) {
        return { isOpen: false, message: 'Cerrado hoy' };
      }

      const isOpen = isRestaurantOpen(restaurantId);

      if (isOpen) {
        const closeTime = daySchedule.close;
        return { isOpen: true, message: `Abierto hasta las ${closeTime}` };
      } else {
        const openTime = daySchedule.open;
        return { isOpen: false, message: `Abre a las ${openTime}` };
      }
    }

    function formatSchedule(restaurantId) {
      const schedule = restaurantSchedules[restaurantId];
      if (!schedule) return '';

      const dayNames = {
        monday: 'Lunes',
        tuesday: 'Martes',
        wednesday: 'Miércoles',
        thursday: 'Jueves',
        friday: 'Viernes',
        saturday: 'Sábado',
        sunday: 'Domingo'
      };

      let scheduleHTML = '<div style="font-size: 13px; color: #495057; line-height: 1.8;">';
      
      Object.keys(dayNames).forEach(day => {
        const daySchedule = schedule.schedule[day];
        const dayLabel = dayNames[day];
        
        if (!daySchedule) {
          scheduleHTML += `<div><strong>${dayLabel}:</strong> Cerrado</div>`;
        } else {
          scheduleHTML += `<div><strong>${dayLabel}:</strong> ${daySchedule.open} - ${daySchedule.close}</div>`;
        }
      });

      scheduleHTML += '</div>';
      return scheduleHTML;
    }

    // Search functionality
    const searchDatabase = [
      // Pizza Bella
      { type: 'restaurant', restaurant: 'pizza', name: 'Pizza Bella', category: 'Pizzería italiana', icon: '🍕', rating: '4.8', time: '25-35 min', gradient: 'pizza' },
      { type: 'item', restaurant: 'pizza', restaurantName: 'Pizza Bella', name: 'Pizza Margarita', category: 'pizzas', description: 'Salsa de tomate, mozzarella fresca, albahaca', price: 8990, icon: '��', gradient: 'pizza' },
      { type: 'item', restaurant: 'pizza', restaurantName: 'Pizza Bella', name: 'Pizza Pepperoni', category: 'pizzas', description: 'Pepperoni premium, queso mozzarella, orégano', price: 10990, icon: '🍕', gradient: 'pizza' },
      { type: 'item', restaurant: 'pizza', restaurantName: 'Pizza Bella', name: 'Pizza Cuatro Quesos', category: 'pizzas', description: 'Mozzarella, gorgonzola, parmesano, provolone', price: 11990, icon: '🍕', gradient: 'pizza' },
      { type: 'item', restaurant: 'pizza', restaurantName: 'Pizza Bella', name: 'Tiramisú', category: 'postres', description: 'Postre italiano tradicional', price: 4990, icon: '🍰', gradient: 'pizza' },
      
      // Sushi Master
      { type: 'restaurant', restaurant: 'sushi', name: 'Sushi Master', category: 'Comida japonesa', icon: '��', rating: '4.9', time: '30-40 min', gradient: 'sushi' },
      { type: 'item', restaurant: 'sushi', restaurantName: 'Sushi Master', name: 'Sushi Combinado', category: 'sushi', description: '12 piezas variadas de nigiri y maki', price: 14990, icon: '🍣', gradient: 'sushi' },
      { type: 'item', restaurant: 'sushi', restaurantName: 'Sushi Master', name: 'Bento Box', category: 'sushi', description: 'Teriyaki, arroz, edamame, ensalada y tempura', price: 12990, icon: '🍱', gradient: 'sushi' },
      { type: 'item', restaurant: 'sushi', restaurantName: 'Sushi Master', name: 'Ramen Especial', category: 'calientes', description: 'Caldo de cerdo, fideos, huevo, cebollín', price: 9990, icon: '🍜', gradient: 'sushi' },
      { type: 'item', restaurant: 'sushi', restaurantName: 'Sushi Master', name: 'Mochi', category: 'postres', description: 'Postre japonés de arroz (3 unidades)', price: 3990, icon: '🍡', gradient: 'sushi' },
      
      // Burger House
      { type: 'restaurant', restaurant: 'burger', name: 'Burger House', category: 'Hamburguesas gourmet', icon: '🍔', rating: '4.7', time: '20-30 min', gradient: 'burger' },
      { type: 'item', restaurant: 'burger', restaurantName: 'Burger House', name: 'Clásica Burger', category: 'burgers', description: 'Carne 100% res, lechuga, tomate, queso cheddar', price: 7990, icon: '🍔', gradient: 'burger' },
      { type: 'item', restaurant: 'burger', restaurantName: 'Burger House', name: 'BBQ Bacon Burger', category: 'burgers', description: 'Bacon crujiente, salsa BBQ, cebolla crispy', price: 9990, icon: '🍔', gradient: 'burger' },
      { type: 'item', restaurant: 'burger', restaurantName: 'Burger House', name: 'Papas Fritas', category: 'acompañamientos', description: 'Papas fritas crujientes grandes', price: 2990, icon: '🍟', gradient: 'burger' },
      { type: 'item', restaurant: 'burger', restaurantName: 'Burger House', name: 'Milkshake', category: 'postres', description: 'Chocolate, vainilla o frutilla', price: 4490, icon: '🍦', gradient: 'burger' },
      
      // Green Life
      { type: 'restaurant', restaurant: 'healthy', name: 'Green Life', category: 'Comida vegetariana', icon: '���', rating: '4.6', time: '25-35 min', gradient: 'healthy' },
      { type: 'item', restaurant: 'healthy', restaurantName: 'Green Life', name: 'Ensalada César Vegana', category: 'ensaladas', description: 'Lechuga romana, croutones, aderezo vegano', price: 6990, icon: '🥗', gradient: 'healthy' },
      { type: 'item', restaurant: 'healthy', restaurantName: 'Green Life', name: 'Wrap de Falafel', category: 'platos', description: 'Falafel casero, hummus, vegetales frescos', price: 7990, icon: '🥙', gradient: 'healthy' },
      { type: 'item', restaurant: 'healthy', restaurantName: 'Green Life', name: 'Bowl de Quinoa', category: 'platos', description: 'Quinoa, garbanzos, aguacate, vegetales', price: 8990, icon: '🍲', gradient: 'healthy' },
      { type: 'item', restaurant: 'healthy', restaurantName: 'Green Life', name: 'Smoothie Detox', category: 'bebestibles', description: 'Espinaca, mango, plátano, jengibre', price: 4990, icon: '�����', gradient: 'healthy' }
    ];

    let searchTimeout;

    function handleSearch(query) {
      const trimmedQuery = query.trim();
      const clearBtn = document.getElementById('clearSearchBtn');
      const resultsContainer = document.getElementById('searchResults');
      
      // Show/hide clear button
      if (trimmedQuery) {
        clearBtn.style.display = 'flex';
      } else {
        clearBtn.style.display = 'none';
        resultsContainer.style.display = 'none';
        return;
      }

      // Debounce search
      clearTimeout(searchTimeout);
      searchTimeout = setTimeout(() => {
        performSearch(trimmedQuery);
      }, 300);
    }

    function performSearch(query) {
      const resultsContainer = document.getElementById('searchResults');
      const resultsContent = document.getElementById('searchResultsContent');
      const resultsCount = document.getElementById('searchResultsCount');
      
      const lowerQuery = query.toLowerCase();
      
      // Search in database
      const results = searchDatabase.filter(item => {
        return item.name.toLowerCase().includes(lowerQuery) ||
               item.category.toLowerCase().includes(lowerQuery) ||
               (item.description && item.description.toLowerCase().includes(lowerQuery)) ||
               (item.restaurantName && item.restaurantName.toLowerCase().includes(lowerQuery));
      });

      // Show results
      resultsContainer.style.display = 'block';
      resultsCount.textContent = `${results.length} ${results.length === 1 ? 'resultado' : 'resultados'}`;

      if (results.length === 0) {
        resultsContent.innerHTML = `
          <div class="no-results">
            <div class="no-results-icon">���</div>
            <div class="no-results-text">No encontramos resultados</div>
            <div class="no-results-suggestion">Intenta buscar con otras palabras</div>
          </div>
        `;
        return;
      }

      // Render results
      resultsContent.innerHTML = results.map(result => {
        if (result.type === 'restaurant') {
          return `
            <div class="search-result-item" onclick="openProfile('${result.restaurant}')">
              <div class="search-result-icon ${result.gradient}">
                ${result.icon}
              </div>
              <div class="search-result-info">
                <div class="search-result-name">${result.name}</div>
                <div class="search-result-type">${result.category}</div>
                <div class="search-result-meta">
                  <span>⭐ ${result.rating}</span>
                  <span>🕐 ${result.time}</span>
                </div>
              </div>
            </div>
          `;
        } else {
          return `
            <div class="search-result-item" onclick="openProfileAndItem('${result.restaurant}', '${result.name}')">
              <div class="search-result-icon ${result.gradient}">
                ${result.icon}
              </div>
              <div class="search-result-info">
                <div class="search-result-name">${result.name}</div>
                <div class="search-result-type">${result.description}</div>
                <div class="search-result-meta">
                  <span class="search-result-restaurant">${result.restaurantName}</span>
                  <span>$${result.price.toLocaleString('es-CL')}</span>
                </div>
              </div>
            </div>
          `;
        }
      }).join('');
    }

    function clearSearch() {
      const searchInput = document.getElementById('searchInput');
      const clearBtn = document.getElementById('clearSearchBtn');
      const resultsContainer = document.getElementById('searchResults');
      
      searchInput.value = '';
      clearBtn.style.display = 'none';
      resultsContainer.style.display = 'none';
      searchInput.focus();
    }

    // Bottom Navigation functionality
    function navigateToSection(section) {
      const navItems = document.querySelectorAll('.bottom-nav-item');
      
      // Update active state
      navItems.forEach((item, index) => {
        item.classList.remove('active');
      });
      
      const sectionIndex = {
        'home': 0,
        'search': 1,
        'cart': 2,
        'favorites': 3,
        'profile': 4
      };
      
      navItems[sectionIndex[section]].classList.add('active');
      
      // Navigate to section
      switch(section) {
        case 'home':
          // Close any open profile
          closeProfile();
          // Show all main sections
          document.querySelector('.restaurants-section').style.display = 'block';
          document.querySelector('.categories-section').style.display = 'block';
          document.querySelector('.search-section').style.display = 'block';
          document.querySelector('.featured-carousel').style.display = 'block';
          document.getElementById('favoritesSection').style.display = 'none';
          // Scroll to top
          window.scrollTo({ top: 0, behavior: 'smooth' });
          break;
          
        case 'search':
          // Close any open profile
          closeProfile();
          // Focus search input
          const searchInput = document.getElementById('searchInput');
          searchInput.scrollIntoView({ behavior: 'smooth', block: 'center' });
          setTimeout(() => searchInput.focus(), 300);
          break;
          
        case 'cart':
          // Handle cart navigation
          if (cart.length === 0) {
            // Show empty cart message
            const emptyCartMessage = document.createElement('div');
            emptyCartMessage.style.cssText = `
              position: fixed;
              top: 50%;
              left: 50%;
              transform: translate(-50%, -50%);
              background: white;
              padding: 24px;
              border-radius: 16px;
              box-shadow: 0 8px 32px rgba(0,0,0,0.3);
              z-index: 1000;
              text-align: center;
              max-width: 300px;
            `;
            emptyCartMessage.innerHTML = `
              <div style="font-size: 48px; margin-bottom: 12px;">��</div>
              <div style="font-size: 16px; font-weight: 700; color: #212529; margin-bottom: 8px;">Carrito Vacío</div>
              <div style="font-size: 14px; color: #495057; margin-bottom: 16px;">Agrega productos de los restaurantes para hacer tu pedido</div>
              <button onclick="this.parentElement.remove()" style="background: #25D366; color: white; border: none; padding: 10px 20px; border-radius: 8px; font-weight: 600; cursor: pointer;">Entendido</button>
            `;
            document.body.appendChild(emptyCartMessage);
            setTimeout(() => emptyCartMessage.remove(), 4000);
          } else {
            // Scroll to cart
            const cartContainer = document.getElementById('cart');
            cartContainer.scrollIntoView({ behavior: 'smooth', block: 'center' });
          }
          break;
          
        case 'favorites':
          // Close any open profile
          closeProfile();
          // Show favorites section
          document.querySelector('.restaurants-section').style.display = 'none';
          document.querySelector('.categories-section').style.display = 'none';
          document.querySelector('.search-section').style.display = 'none';
          document.querySelector('.featured-carousel').style.display = 'none';
          document.getElementById('favoritesSection').style.display = 'block';
          updateFavoritesSection();
          window.scrollTo({ top: 0, behavior: 'smooth' });
          break;
          
        case 'profile':
          // Show profile message
          const profileMessage = document.createElement('div');
          profileMessage.style.cssText = `
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 24px;
            border-radius: 16px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
            z-index: 1000;
            text-align: center;
            max-width: 300px;
          `;
          profileMessage.innerHTML = `
            <div style="font-size: 48px; margin-bottom: 12px;">👤</div>
            <div style="font-size: 16px; font-weight: 700; color: #212529; margin-bottom: 8px;">Mi Perfil</div>
            <div style="font-size: 14px; color: #495057; margin-bottom: 16px;">Gestiona tu cuenta, pedidos y preferencias</div>
            <button onclick="this.parentElement.remove()" style="background: #25D366; color: white; border: none; padding: 10px 20px; border-radius: 8px; font-weight: 600; cursor: pointer;">Entendido</button>
          `;
          document.body.appendChild(profileMessage);
          setTimeout(() => profileMessage.remove(), 4000);
          break;
      }
    }

    // Update nav badge when cart changes
    function updateNavBadge() {
      const badge = document.getElementById('navCartBadge');
      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      
      if (totalItems > 0) {
        badge.textContent = totalItems;
        badge.style.display = 'block';
      } else {
        badge.style.display = 'none';
      }
    }

    // Favorites functionality (localStorage)
    let favorites = [];

    // Load favorites from localStorage
    function loadFavorites() {
      const stored = localStorage.getItem('foodapp_favorites');
      if (stored) {
        try {
          favorites = JSON.parse(stored);
          updateAllFavoriteIcons();
        } catch (e) {
          favorites = [];
        }
      }
    }

    // Save favorites to localStorage
    function saveFavorites() {
      localStorage.setItem('foodapp_favorites', JSON.stringify(favorites));
    }

    // Toggle favorite from card badge
    function toggleFavoriteFromCard(event, restaurantId) {
      event.stopPropagation();
      event.preventDefault();
      
      const index = favorites.indexOf(restaurantId);
      const badge = document.querySelector(`.favorite-badge[data-restaurant="${restaurantId}"]`);
      const svg = badge.querySelector('svg');
      
      if (index > -1) {
        // Remove from favorites
        favorites.splice(index, 1);
        svg.style.fill = 'none';
        svg.style.stroke = '#495057';
        badge.classList.remove('active');
      } else {
        // Add to favorites
        favorites.push(restaurantId);
        svg.style.fill = '#dc3545';
        svg.style.stroke = '#dc3545';
        badge.classList.add('active');
        
        // Show toast
        showToast('❤️ Agregado a favoritos');
      }
      
      saveFavorites();
      updateFavoriteButton(restaurantId);
      updateFavoritesSection();
    }

    // Toggle favorite from profile button
    function toggleFavorite(restaurantId) {
      const index = favorites.indexOf(restaurantId);
      const btn = document.getElementById(`fav-btn-${restaurantId}`);
      const icon = btn.querySelector('svg');
      const text = document.getElementById(`fav-text-${restaurantId}`);
      
      if (index > -1) {
        // Remove from favorites
        favorites.splice(index, 1);
        btn.classList.remove('active');
        icon.style.fill = 'none';
        text.textContent = 'Agregar a Favoritos';
        showToast('Eliminado de favoritos');
      } else {
        // Add to favorites
        favorites.push(restaurantId);
        btn.classList.add('active');
        icon.style.fill = 'currentColor';
        text.textContent = 'En Favoritos';
        showToast('❤️ Agregado a favoritos');
      }
      
      saveFavorites();
      updateCardBadge(restaurantId);
      updateFavoritesSection();
    }

    // Update card badge icon
    function updateCardBadge(restaurantId) {
      const badge = document.querySelector(`.favorite-badge[data-restaurant="${restaurantId}"]`);
      const svg = badge.querySelector('svg');
      
      if (favorites.includes(restaurantId)) {
        svg.style.fill = '#dc3545';
        svg.style.stroke = '#dc3545';
        badge.classList.add('active');
      } else {
        svg.style.fill = 'none';
        svg.style.stroke = '#495057';
        badge.classList.remove('active');
      }
    }

    // Update profile button
    function updateFavoriteButton(restaurantId) {
      const btn = document.getElementById(`fav-btn-${restaurantId}`);
      if (!btn) return;
      
      const icon = btn.querySelector('svg');
      const text = document.getElementById(`fav-text-${restaurantId}`);
      
      if (favorites.includes(restaurantId)) {
        btn.classList.add('active');
        icon.style.fill = 'currentColor';
        text.textContent = 'En Favoritos';
      } else {
        btn.classList.remove('active');
        icon.style.fill = 'none';
        text.textContent = 'Agregar a Favoritos';
      }
    }

    // Update all favorite icons on page load
    function updateAllFavoriteIcons() {
      favorites.forEach(restaurantId => {
        updateCardBadge(restaurantId);
        updateFavoriteButton(restaurantId);
      });
    }

    // Show toast notification
    function showToast(message) {
      const toast = document.createElement('div');
      toast.style.cssText = `
        position: fixed;
        bottom: 100px;
        left: 50%;
        transform: translateX(-50%);
        background: #212529;
        color: white;
        padding: 12px 20px;
        border-radius: 8px;
        font-size: 14px;
        font-weight: 600;
        z-index: 1001;
        display: flex;
        align-items: center;
        gap: 8px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
      `;
      toast.textContent = message;
      document.body.appendChild(toast);
      
      setTimeout(() => toast.remove(), 2000);
    }

    // Update favorites section
    function updateFavoritesSection() {
      const favoritesEmpty = document.getElementById('favoritesEmpty');
      const favoritesGrid = document.getElementById('favoritesGrid');
      
      if (favorites.length === 0) {
        favoritesEmpty.style.display = 'block';
        favoritesGrid.style.display = 'none';
        return;
      }
      
      favoritesEmpty.style.display = 'none';
      favoritesGrid.style.display = 'grid';
      
      const restaurantData = {
        pizza: { name: 'Pizza Bella', type: 'Pizzería italiana', icon: '🍕', rating: '4.8', time: '25-35 min', gradient: 'pizza' },
        sushi: { name: 'Sushi Master', type: 'Comida japonesa', icon: '🍣', rating: '4.9', time: '30-40 min', gradient: 'sushi' },
        burger: { name: 'Burger House', type: 'Hamburguesas gourmet', icon: '🍔', rating: '4.7', time: '20-30 min', gradient: 'burger' },
        healthy: { name: 'Green Life', type: 'Comida vegetariana', icon: '🥗', rating: '4.6', time: '25-35 min', gradient: 'healthy' }
      };
      
      favoritesGrid.innerHTML = favorites.map(restaurantId => {
        const data = restaurantData[restaurantId];
        if (!data) return '';
        
        const status = getRestaurantStatus(restaurantId);
        
        return `
          <div class="restaurant-card" onclick="openProfile('${restaurantId}')">
            <div class="restaurant-image ${data.gradient}">
              ${data.icon}
              <div class="restaurant-profile">👨‍🍳</div>
              <div class="favorite-badge active" data-restaurant="${restaurantId}" onclick="toggleFavoriteFromCard(event, '${restaurantId}')">
                <svg viewBox="0 0 24 24" fill="#dc3545" stroke="#dc3545" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
                </svg>
              </div>
            </div>
            <div class="restaurant-info">
              <div class="restaurant-header">
                <h3 class="restaurant-name">${data.name}</h3>
                <p class="restaurant-type">${data.type}</p>
              </div>
              <div class="restaurant-status ${status.isOpen ? 'open' : 'closed'}">
                ${status.isOpen ? '🟢' : '🔴'} ${status.isOpen ? 'Abierto' : 'Cerrado'}
              </div>
              <div class="restaurant-details">
                <div class="rating">
                  <span>⭐</span>
                  <span>${data.rating}</span>
                </div>
                <div class="delivery-time">
                  <span>🕐</span>
                  <span>${data.time}</span>
                </div>
              </div>
              <button class="whatsapp-btn" onclick="event.stopPropagation(); openProfile('${restaurantId}')">
                🍽️
                <span class="whatsapp-text">Ver Menú</span>
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    // Initialize favorites on page load
    document.addEventListener('DOMContentLoaded', () => {
      loadFavorites();
    });

    // Category filter functionality
    let activeCategory = 'todos';

    function filterByCategory(category) {
      const categoryCards = document.querySelectorAll('.category-card');
      const restaurantCards = document.querySelectorAll('.restaurant-card');
      const restaurantsSection = document.querySelector('.restaurants-section');
      
      // Set active category
      activeCategory = category;
      
      // Update active state on category cards
      categoryCards.forEach(card => {
        if (card.getAttribute('data-category') === category) {
          card.classList.add('active');
        } else {
          card.classList.remove('active');
        }
      });
      
      // Filter restaurants
      if (category === 'todos') {
        // Show all restaurants
        restaurantCards.forEach(card => {
          card.style.display = 'flex';
        });
      } else {
        // Filter by category
        restaurantCards.forEach(card => {
          const categories = card.getAttribute('data-categories');
          if (categories && categories.includes(category)) {
            card.style.display = 'flex';
          } else {
            card.style.display = 'none';
          }
        });
      }
      
      // Scroll to restaurants section smoothly
      restaurantsSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9a8e042db58088ab',t:'MTc2NDg3OTc1MS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
