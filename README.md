Warehouse Management System (WMS)

📋 Project Overview

A comprehensive Warehouse Management System built with a Spring Boot backend and Vue.js frontend. The system provides complete warehouse management functionalities including user management, warehouse management, goods categorization, inventory management, and in/outbound record tracking.

🏗️ Technology Stack

Backend

• Spring Boot 2.6.7 - Backend framework

• MyBatis Plus 3.4.1 - ORM framework

• MySQL 5.1.44 - Database

• JDK 1.8 - Java runtime

• Maven - Build tool

• Swagger 2.7.0 - API documentation

Frontend

• Vue 3 - Frontend framework

• Element Plus - UI component library

• Vue Router 4 - Routing

• Vuex - State management

• Axios - HTTP client

• Node.js - Runtime environment

• npm - Package manager

📁 Project Structure

Backend Structure


wms/
├── src/
│   ├── main/
│   │   ├── java/com/wms/
│   │   │   ├── controller/    # Controllers
│   │   │   ├── entity/        # Entity classes
│   │   │   ├── mapper/        # Data access layer
│   │   │   └── service/       # Business logic
│   │   └── resources/
│   │       ├── mapper/        # MyBatis XML mappings
│   │       ├── application.yml # Configuration
│   │       └── application-dev.yml
│   └── test/                  # Test code
├── pom.xml                   # Maven dependencies
└── target/                   # Compiled output


Frontend Structure


wms-web/
├── public/                   # Static assets
├── src/
│   ├── assets/              # Resource files
│   ├── components/          # Vue components
│   │   ├── admin/           # Admin management
│   │   ├── goods/           # Goods management
│   │   ├── goodstype/       # Category management
│   │   ├── record/          # Record management
│   │   ├── storage/         # Warehouse management
│   │   ├── user/            # User management
│   │   ├── AppAside.vue     # Sidebar component
│   │   ├── AppHeader.vue    # Header component
│   │   ├── HomePage.vue     # Home page
│   │   ├── MainIndex.vue    # Main page
│   │   └── LoginPage.vue    # Login page
│   ├── router/              # Route configuration
│   ├── store/               # Vuex store
│   ├── App.vue              # Root component
│   └── main.js              # Main entry
├── .eslintrc.js             # ESLint config
├── vue.config.js            # Vue config
├── package.json             # npm dependencies
└── babel.config.js          # Babel config


🗄️ Database Schema

Core database tables:

1. user - User accounts
2. menu - Menu items
3. storage - Warehouse information
4. goodsType - Goods categories
5. goods - Inventory items
6. record - In/outbound records

Complete SQL schema is provided in the project.

⚙️ Prerequisites

Development Environment

• JDK 1.8+

• Node.js 14+

• MySQL 5.7+

• Maven 3.6+

• npm 6+

Port Configuration

• Frontend: 8080

• Backend: 8090

• Database: 3306

🚀 Quick Start

Step 1: Database Setup

1. Install and start MySQL service
2. Create database:
   CREATE DATABASE wms02 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   
3. Import SQL schema (located in project sql folder)

Step 2: Backend Configuration

1. Update database configuration (src/main/resources/application.yml):
   spring:
     datasource:
       driver-class-name: com.mysql.jdbc.Driver
       url: jdbc:mysql://localhost:3306/wms02?useUnicode=true&characterEncoding=UTF-8&useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
       username: root
       password: your_password
   

2. Configure port (if needed):
   server:
     port: 8090
   

Step 3: Start Backend

1. Navigate to backend directory:
   cd wms
   

2. Compile with Maven:
   mvn clean compile
   

3. Run Spring Boot application:
   mvn spring-boot:run
   
   Or run WmsApplication.java directly from IDE

4. Verify backend is running:
   • Access: http://localhost:8090

   • API Docs: http://localhost:8090/swagger-ui.html

Step 4: Configure and Start Frontend

1. Navigate to frontend directory:
   cd wms-web
   

2. Install dependencies:
   npm install
   

3. Configure API proxy (vue.config.js):
   module.exports = {
     devServer: {
       port: 8080,
       proxy: {
         '/api': {
           target: 'http://localhost:8090',
           changeOrigin: true
         }
       }
     }
   }
   

4. Start development server:
   npm run serve
   

5. Access the application:
   • URL: http://localhost:8080

   • Default credentials: admin/root

📦 Building for Production

Build Backend

cd wms
mvn clean package


JAR file will be in target/wms-1.0.0.jar

Build Frontend

cd wms-web
npm run build


Built files will be in dist/ directory

🔧 Troubleshooting

1. MySQL Connection Issues

• Verify MySQL service is running

• Check database username and password

• Ensure database wms02 exists

• Confirm port 3306 is available

2. Frontend Startup Failures

• Check Node.js and npm versions

• Clear npm cache: npm cache clean --force

• Reinstall dependencies: rm -rf node_modules && npm install

3. API Call Failures

• Verify backend is running

• Check proxy configuration

• Review CORS settings

4. Menu Internationalization

To fix Chinese menu items (like "物品管理"):
• Update Vuex store menu mapping in store/index.js

• Ensure backend returns English menu data

• Clear browser cache and re-login

🔄 Key Features

User Management

• CRUD operations for users

• Role-based access control (Super Admin, Admin, Regular User)

• User profile maintenance

Warehouse ManaWarehouse Management System (WMS)

📋 Project Overview

A comprehensive Warehouse Management System built with a Spring Boot backend and Vue.js frontend. The system provides complete warehouse management functionalities including user management, warehouse management, goods categorization, inventory management, and in/outbound record tracking.

🏗️ Technology Stack

Backend

• Spring Boot 2.6.7 - Backend framework

• MyBatis Plus 3.4.1 - ORM framework

• MySQL 5.1.44 - Database

• JDK 1.8 - Java runtime

• Maven - Build tool

• Swagger 2.7.0 - API documentation

Frontend

• Vue 3 - Frontend framework

• Element Plus - UI component library

• Vue Router 4 - Routing

• Vuex - State management

• Axios - HTTP client

• Node.js - Runtime environment

• npm - Package manager

📁 Project Structure

Backend Structure


wms/
├── src/
│   ├── main/
│   │   ├── java/com/wms/
│   │   │   ├── controller/    # Controllers
│   │   │   ├── entity/        # Entity classes
│   │   │   ├── mapper/        # Data access layer
│   │   │   └── service/       # Business logic
│   │   └── resources/
│   │       ├── mapper/        # MyBatis XML mappings
│   │       ├── application.yml # Configuration
│   │       └── application-dev.yml
│   └── test/                  # Test code
├── pom.xml                   # Maven dependencies
└── target/                   # Compiled output


Frontend Structure


wms-web/
├── public/                   # Static assets
├── src/
│   ├── assets/              # Resource files
│   ├── components/          # Vue components
│   │   ├── admin/           # Admin management
│   │   ├── goods/           # Goods management
│   │   ├── goodstype/       # Category management
│   │   ├── record/          # Record management
│   │   ├── storage/         # Warehouse management
│   │   ├── user/            # User management
│   │   ├── AppAside.vue     # Sidebar component
│   │   ├── AppHeader.vue    # Header component
│   │   ├── HomePage.vue     # Home page
│   │   ├── MainIndex.vue    # Main page
│   │   └── LoginPage.vue    # Login page
│   ├── router/              # Route configuration
│   ├── store/               # Vuex store
│   ├── App.vue              # Root component
│   └── main.js              # Main entry
├── .eslintrc.js             # ESLint config
├── vue.config.js            # Vue config
├── package.json             # npm dependencies
└── babel.config.js          # Babel config


🗄️ Database Schema

Core database tables:

1. user - User accounts
2. menu - Menu items
3. storage - Warehouse information
4. goodsType - Goods categories
5. goods - Inventory items
6. record - In/outbound records

Complete SQL schema is provided in the project.

⚙️ Prerequisites

Development Environment

• JDK 1.8+

• Node.js 14+

• MySQL 5.7+

• Maven 3.6+

• npm 6+

Port Configuration

• Frontend: 8080

• Backend: 8090

• Database: 3306

🚀 Quick Start

Step 1: Database Setup

1. Install and start MySQL service
2. Create database:
   CREATE DATABASE wms02 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   
3. Import SQL schema (located in project sql folder)

Step 2: Backend Configuration

1. Update database configuration (src/main/resources/application.yml):
   spring:
     datasource:
       driver-class-name: com.mysql.jdbc.Driver
       url: jdbc:mysql://localhost:3306/wms02?useUnicode=true&characterEncoding=UTF-8&useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
       username: root
       password: your_password
   

2. Configure port (if needed):
   server:
     port: 8090
   

Step 3: Start Backend

1. Navigate to backend directory:
   cd wms
   

2. Compile with Maven:
   mvn clean compile
   

3. Run Spring Boot application:
   mvn spring-boot:run
   
   Or run WmsApplication.java directly from IDE

4. Verify backend is running:
   • Access: http://localhost:8090

   • API Docs: http://localhost:8090/swagger-ui.html

Step 4: Configure and Start Frontend

1. Navigate to frontend directory:
   cd wms-web
   

2. Install dependencies:
   npm install
   

3. Configure API proxy (vue.config.js):
   module.exports = {
     devServer: {
       port: 8080,
       proxy: {
         '/api': {
           target: 'http://localhost:8090',
           changeOrigin: true
         }
       }
     }
   }
   

4. Start development server:
   npm run serve
   

5. Access the application:
   • URL: http://localhost:8080

   • Default credentials: admin/root

📦 Building for Production

Build Backend

cd wms
mvn clean package


JAR file will be in target/wms-1.0.0.jar

Build Frontend

cd wms-web
npm run build


Built files will be in dist/ directory

🔧 Troubleshooting

1. MySQL Connection Issues

• Verify MySQL service is running

• Check database username and password

• Ensure database wms02 exists

• Confirm port 3306 is available

2. Frontend Startup Failures

• Check Node.js and npm versions

• Clear npm cache: npm cache clean --force

• Reinstall dependencies: rm -rf node_modules && npm install

3. API Call Failures

• Verify backend is running

• Check proxy configuration

• Review CORS settings

4. Menu Internationalization

• Update Vuex store menu mapping in store/index.js

• Ensure backend returns English menu data

• Clear browser cache and re-login

🔄 Key Features

User Management

• CRUD operations for users

• Role-based access control (Super Admin, Admin, Regular User)

• User profile maintenance

Warehouse Management

• Warehouse information management

• Warehouse categorization

Inventory Management

• Goods informaWarehouse Management System (WMS)

📋 Project Overview

A comprehensive Warehouse Management System built with a Spring Boot backend and Vue.js frontend. The system provides complete warehouse management functionalities including user management, warehouse management, goods categorization, inventory management, and in/outbound record tracking.

🏗️ Technology Stack

Backend

• Spring Boot 2.6.7 - Backend framework

• MyBatis Plus 3.4.1 - ORM framework

• MySQL 5.1.44 - Database

• JDK 1.8 - Java runtime

• Maven - Build tool

• Swagger 2.7.0 - API documentation

Frontend

• Vue 3 - Frontend framework

• Element Plus - UI component library

• Vue Router 4 - Routing

• Vuex - State management

• Axios - HTTP client

• Node.js - Runtime environment

• npm - Package manager

📁 Project Structure

Backend Structure


wms/
├── src/
│   ├── main/
│   │   ├── java/com/wms/
│   │   │   ├── controller/    # Controllers
│   │   │   ├── entity/        # Entity classes
│   │   │   ├── mapper/        # Data access layer
│   │   │   └── service/       # Business logic
│   │   └── resources/
│   │       ├── mapper/        # MyBatis XML mappings
│   │       ├── application.yml # Configuration
│   │       └── application-dev.yml
│   └── test/                  # Test code
├── pom.xml                   # Maven dependencies
└── target/                   # Compiled output


Frontend Structure


wms-web/
├── public/                   # Static assets
├── src/
│   ├── assets/              # Resource files
│   ├── components/          # Vue components
│   │   ├── admin/           # Admin management
│   │   ├── goods/           # Goods management
│   │   ├── goodstype/       # Category management
│   │   ├── record/          # Record management
│   │   ├── storage/         # Warehouse management
│   │   ├── user/            # User management
│   │   ├── AppAside.vue     # Sidebar component
│   │   ├── AppWarehouse Management System (WMS)

📋 Project Overview

A comprehensive Warehouse Management System built with a Spring Boot backend and Vue.js frontend. The system provides complete warehouse management functionalities including user management, warehouse management, goods categorization, inventory management, and in/outbound record tracking.

🏗️ Technology Stack

Backend

• Spring Boot 2.6.7 - Backend framework

• MyBatis Plus 3.4.1 - ORM framework

• MySQL 5.1.44 - Database

• JDK 1.8 - Java runtime

• Maven - Build tool

• Swagger 2.7.0 - API documentation

Frontend

• Vue 3 - Frontend framework

• Element Plus - UI component library

• Vue Router 4 - Routing

• Vuex - State management

• Axios - HTTP client

• Node.js - Runtime environment

• npm - Package manager

📁 Project Structure

Backend Structure


wms/
├── src/
│   ├── main/
│   │   ├── java/com/wms/
│   │   │   ├── controller/    # Controllers
│   │   │   ├── entity/        # Entity classes
│   │   │   ├── mapper/        # Data access layer
│   │   │   └── service/       # Business logic
│   │   └── resources/
│   │       ├── mapper/        # MyBatis XML mappings
│   │       ├── application.yml # Configuration
│   │       └── application-dev.yml
│   └── test/                  # Test code
├── pom.xml                   # Maven dependencies
└── target/                   # Compiled output


Frontend Structure


wms-web/
├── public/                   # Static assets
├── src/
│   ├── assets/              # Resource files
│   ├── components/          # Vue components
│   │   ├── admin/           # Admin management
│   │   ├── goods/           # Goods management
│   │   ├── goodstype/       # Category management
│   │   ├── record/          # Record management
│   │   ├── storage/         # Warehouse management
│   │   ├── user/            # User management
│   │   ├── AppAside.vue     # Sidebar component
│   │   ├── AppHeader.vue    # Header component
│   │   ├── HomePage.vue     # Home page
│   │   ├── MainIndex.vue    # Main page
│   │   └── LoginPage.vue    # Login page
│   ├── router/              # Route configuration
│   ├── store/               # Vuex store
│   ├── App.vue              # Root component
│   └── main.js              # Main entry
├── .eslintrc.js             # ESLint config
├── vue.config.js            # Vue config
├── package.json             # npm dependencies
└── babel.config.js          # Babel config


🗄️ Database Schema

Core database tables:

1. user - User accounts
2. menu - Menu items
3. storage - Warehouse information
4. goodsType - Goods categories
5. goods - Inventory items
6. record - In/outbound records

Complete SQL schema is provided in the project.

⚙️ Prerequisites

Development Environment

• JDK 1.8+

• Node.js 14+

• MySQL 5.7+

• Maven 3.6+

• npm 6+

Port Configuration

• Frontend: 8080

• Backend: 8090

• Database: 3306

🚀 Quick Start

Step 1: Database Setup

1. Install and start MySQL service
2. Create database:
   CREATE DATABASE wms02 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   
3. Import SQL schema (located in project sql folder)

Step 2: Backend Configuration

1. Update database configuration (src/main/resources/application.yml):
   spring:
     datasource:
       driver-class-name: com.mysql.jdbc.Driver
       url: jdbc:mysql://localhost:3306/wms02?useUnicode=true&characterEncoding=UTF-8&useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
       username: root
       password: your_password
   

2. Configure port (if needed):
   server:
     port: 8090
   

Step 3: Start Backend

1. Navigate to backend directory:
   cd wms
   

2. Compile with Maven:
   mvn clean compile
   

3. Run Spring Boot application:
   mvn spring-boot:run
   
   Or run WmsApplication.java directly from IDE

4. Verify backend is running:
   • Access: http://localhost:8090

   • API Docs: http://localhost:8090/swagger-ui.html

Step 4: Configure and Start Frontend

1. Navigate to frontend directory:
   cd wms-web
   

2. Install dependencies:
   npm install
   

3. Configure API proxy (vue.config.js):
   module.exports = {
     devServer: {
       port: 8080,
       proxy: {
         '/api': {
           target: 'http://localhost:8090',
           changeOrigin: true
         }
       }
     }
   }
   

4. Start development server:
   npm run serve
   

5. Access the application:
   • URL: http://localhost:8080

   • Default credentials: admin/root

📦 Building for Production

Build Backend

cd wms
mvn clean package


JAR file will be in target/wms-1.0.0.jar

Build Frontend

cd wms-web
npm run build


Built files will be in dist/ directory

🔧 Troubleshooting

1. MySQL Connection Issues

• Verify MySQL service is running

• Check database username and password

• Ensure database wms02 exists

• Confirm port 3306 is available

2. Frontend Startup Failures

• Check Node.js and npm versions

• Clear npm cache: npm cache clean --force

• Reinstall dependencies: rm -rf node_modules && npm install

3. API Call Failures

• Verify backend is running

• Check proxy configuration

• Review CORS settings

4. Menu Internationalization

To fix Chinese menu items (like "物品管理"):
• Update Vuex store menu mapping in store/index.js

• Ensure backend returns English menu data

• Clear browser cache and re-login

🔄 Key Features

User Management

• CRUD operations for users

• Role-based access control (Super Admin, Admin, Regular User)

• User profile maintenance

Warehouse Management

• Warehouse information management

• Warehouse categorization

Inventory Management

• Goods information management

• Category management

• Stock level tracking

In/Outbound Management

• Goods inbound operations

• Goods outbound operations

• Transaction record tracking

System Features

• Responsive design

• Multi-language support (Chinese/English)

• Authentication and authorization

• Data pagination

• Form validation

• Operation logging

📄 License

This project is for educational purposes, licensed under MIT License.

🤝 Contributing

1. Fork the project
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

📞 Contact

For issues or questions:
• Create an Issue

• Email contact

Note: First login uses default credentials (admin/root). The system interface is fully internationalized with English as the primary language.Header.vue    # Header component
│   │   ├── HomePage.vue     # Home page
│   │   ├── MainIndex.vue    # Main page
│   │   └── LoginPage.vue    # Login page
│   ├── router/              # Route configuration
│   ├── store/               # Vuex store
│   ├── App.vue              # Root component
│   └── main.js              # Main entry
├── .eslintrc.js             # ESLint config
├── vue.config.js            # Vue config
├── package.json             # npm dependencies
└── babel.config.js          # Babel config


🗄️ Database Schema

Core database tables:

1. user - User accounts
2. menu - Menu items
3. storage - Warehouse information
4. goodsType - Goods categories
5. goods - Inventory items
6. record - In/outbound records

Complete SQL schema is provided in the project.

⚙️ Prerequisites

Development Environment

• JDK 1.8+

• Node.js 14+

• MySQL 5.7+

• Maven 3.6+

• npm 6+

Port Configuration

• Frontend: 8080

• Backend: 8090

• Database: 3306

🚀 Quick Start

Step 1: Database Setup

1. Install and start MySQL service
2. Create database:
   CREATE DATABASE wms02 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   
3. Import SQL schema (located in project sql folder)

Step 2: Backend Configuration

1. Update database configuration (src/main/resources/application.yml):
   spring:
     datasource:
       driver-class-name: com.mysql.jdbc.Driver
       url: jdbc:mysql://localhost:3306/wms02?useUnicode=true&characterEncoding=UTF-8&useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
       username: root
       password: your_password
   

2. Configure port (if needed):
   server:
     port: 8090
   

Step 3: Start Backend

1. Navigate to backend directory:
   cd wms
   

2. Compile with Maven:
   mvn clean compile
   

3. Run Spring Boot application:
   mvn spring-boot:run
   
   Or run WmsApplication.java directly from IDE

4. Verify backend is running:
   • Access: http://localhost:8090

   • API Docs: http://localhost:8090/swagger-ui.html

Step 4: Configure and Start Frontend

1. Navigate to frontend directory:
   cd wms-web
   

2. Install dependencies:
   npm install
   

3. Configure API proxy (vue.config.js):
   module.exports = {
     devServer: {
       port: 8080,
       proxy: {
         '/api': {
           target: 'http://localhost:8090',
           changeOrigin: true
         }
       }
     }
   }
   

4. Start development server:
   npm run serve
   

5. Access the application:
   • URL: http://localhost:8080

   • Default credentials: admin/root

📦 Building for Production

Build Backend

cd wms
mvn clean package


JAR file will be in target/wms-1.0.0.jar

Build Frontend

cd wms-web
npm run build


Built files will be in dist/ directory

🔧 Troubleshooting

1. MySQL Connection Issues

• Verify MySQL service is running

• Check database username and password

• Ensure database wms02 exists

• Confirm port 3306 is available

2. Frontend Startup Failures

• Check Node.js and npm versions

• Clear npm cache: npm cache clean --force

• Reinstall dependencies: rm -rf node_modules && npm install

3. API Call Failures

• Verify backend is running

• Check proxy configuration

• Review CORS settings

4. Menu Internationalization

To fix Chinese menu items (like "物品管理"):
• Update Vuex store menu mapping in store/index.js

• Ensure backend returns English menu data

• Clear browser cache and re-login

🔄 Key Features

User Management

• CRUD operations for users

• Role-based access control (Super Admin, Admin, Regular User)

• User profile maintenance

Warehouse Management

• Warehouse information management

• Warehouse categorization

Inventory Management

• Goods information management

• Category management

• Stock level tracking

In/Outbound Management

• Goods inbound operations

• Goods outbound operations

• Transaction record tracking

System Features

• Responsive design

• Multi-language support (Chinese/English)

• Authentication and authorization

• Data pagination

• Form validation

• Operation logging

📄 License

This project is for educational purposes, licensed under MIT License.

🤝 Contributing

1. Fork the project
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

📞 Contact

For issues or questions:
• Create an Issue

• Email contact

Note: First login uses default credentials (admin/root). The system interface is fully internationalized with English as the primary language.tion management

• Category management

• Stock level tracking

In/Outbound Management

• Goods inbound operations

• Goods outbound operations

• Transaction record tracking

System Features

• Responsive design

• Multi-language support (Chinese/English)

• Authentication and authorization

• Data pagination

• Form validation

• Operation logging

📄 License

This project is for educational purposes, licensed under MIT License.

🤝 Contributing

1. Fork the project
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

📞 Contact

For issues or questions:
• Create an Issue

• Email contact

Note: First login uses default credentials (admin/root). The system interface is fully internationalized with English as the primary language.gement

• Warehouse information management

• Warehouse categorization

Inventory Management

• Goods information management

• Category management

• Stock level tracking

In/Outbound Management

• Goods inbound operations

• Goods outbound operations

• Transaction record tracking

System Features

• Responsive design

• Multi-language support (Chinese/English)

• Authentication and authorization

• Data pagination

• Form validation

• Operation logging

📄 License

This project is for educational purposes, licensed under MIT License.

🤝 Contributing

1. Fork the project
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

📞 Contact

For issues or questions:
• Create an Issue

• Email contact

Note: First login uses default credentials (admin/root). The system interface is fully internationalized with English as the primary language.
