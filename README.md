# AetherBloom - GG60AYL

![AetherBloom Logo Placeholder](https://via.placeholder.com/150x50?text=AetherBloom+Logo)

## 🌌 Welcome to AetherBloom - GG60AYL 🌸

**AetherBloom** is more than just a platform; it's a digital sanctuary where creativity blossoms, unique visions find their light, and genuine connections flourish between creators and patrons. In a world saturated with the mass-produced and the algorithmically driven, AetherBloom stands as a curated oasis, dedicated to celebrating the authentic, the handcrafted, and the deeply imaginative.

GG60AYL is our internal project identifier, signifying the genesis of a space designed for discovery, appreciation, and mindful interaction.

## ✨ About The Project

AetherBloom was born from a desire to cultivate a meaningful online experience. We observed a growing disconnect between creators pouring their soul into their work and the audiences yearning for something beyond the ordinary. Traditional marketplaces often dilute the essence of unique creations amidst an ocean of commercialism, and social platforms struggle to provide the focus and direct connection creators truly need.

Our mission is to bridge this gap. AetherBloom is a meticulously designed Ruby on Rails application that empowers artists, artisans, and innovators to showcase their digital and physical masterpieces in a pristine, inspiring environment. It's a place where patrons can wander through "digital gardens" of art, craft, and ingenuity, discovering items that resonate with their aesthetic and values, and engaging directly with the minds behind the magic.

**Our Core Philosophy:**

*   **Curated Excellence:** Every listing is a testament to skill, passion, and originality. We prioritize quality over quantity, fostering an environment of genuine artistry.
*   **Empowering Creators:** Providing robust tools and a supportive community for artists to manage their creations, connect with their audience, and thrive.
*   **Mindful Discovery:** Designing an intuitive and aesthetically pleasing experience for patrons to explore, collect, and be inspired, free from overwhelming noise.
*   **Community & Connection:** Facilitating authentic interactions, discussions, and a sense of belonging among kindred spirits.
*   **Sustainable Creativity:** Building a platform that supports the long-term viability and growth of independent creators.

AetherBloom aims to be the go-to destination for those who appreciate the unique, the handmade, and the beautifully envisioned – a true marketplace for the soul.

## 🌟 Key Features

AetherBloom is engineered with a rich set of features designed to enhance the experience for both creators and patrons. Built on the robust foundation of Ruby on Rails, we leverage its conventions and ecosystem to deliver a secure, scalable, and delightful user experience.

### 🎨 For Creators (The Gardeners)

*   **Intuitive Creator Dashboard:** A personalized hub to manage all aspects of their presence, from listings to orders and analytics.
*   **Rich Media Listing Management:** Effortlessly upload high-resolution images, video clips, and even 3D models (for digital art) to showcase creations in their best light. Comprehensive tools for adding detailed descriptions, categories, tags, and custom attributes.
*   **Secure Shop Management:** Define pricing structures, shipping options (for physical goods), and digital delivery methods with ease.
*   **Order & Inventory Tracking:** Real-time updates on orders, automated inventory management, and shipping label generation integrations.
*   **Direct Messaging System:** Private, secure communication channel to interact directly with interested patrons, answer questions, and discuss custom commissions.
*   **Performance Analytics:** Gain insights into listing views, sales trends, and customer engagement to help optimize their offerings.
*   **Portfolio & Profile Customization:** Extensive options to personalize their public profile, tell their story, and present their artistic journey.

### 🛍️ For Patrons (The Bloom Seekers)

*   **Curated Discovery Engine:** Beyond simple search, AetherBloom offers thoughtfully curated collections, editor's picks, and "blooming" sections that highlight new, trending, and unique pieces.
*   **Advanced Search & Filtering:** Powerful search capabilities with granular filtering options by category, medium, style, price range, and creator.
*   **Immersive Product Pages:** Detailed views of creations with zoomable images, embedded videos, comprehensive descriptions, and creator bios.
*   **Secure & Seamless Checkout:** Integration with industry-leading payment gateways (e.g., Stripe) for a smooth and secure transaction process.
*   **Personalized "Gardens" (Wishlists & Collections):** Users can create their own private or public collections of favorite items, inspiring pieces, or gift ideas.
*   **Interactive Community Spaces:** Comment sections on listings, creator Q&A forums, and discussions around various artistic themes.
*   **Review & Rating System:** Honest feedback mechanisms to build trust and inform future patrons.
*   **Order History & Tracking:** Easily access past orders, track current shipments, and manage returns.

### ⚙️ Under the Hood (Technical Features)

*   **Ruby on Rails Framework:** Utilizing Rails 7 for its convention-over-configuration philosophy, robust security features, and extensive ecosystem.
*   **PostgreSQL Database:** A powerful, open-source object-relational database known for its reliability and feature richness, handling our complex data structures.
*   **Active Storage:** Seamlessly managing file uploads (images, videos, digital assets) with support for cloud storage services (e.g., AWS S3).
*   **Action Mailer:** For reliable and customizable email notifications (order confirmations, messages, updates).
*   **Stimulus JS:** Enhancing the frontend with lightweight, modern JavaScript without the overhead of heavy frameworks, perfectly complementing Rails.
*   **Tailwind CSS:** For a utility-first CSS approach, enabling rapid and consistent UI development with high customizability.
*   **Devise:** Robust and flexible authentication solution for user management.
*   **Stripe Integration:** For secure and compliant payment processing.
*   **Sidekiq (with Redis):** For efficient asynchronous job processing (e.g., image resizing, email sending, data crunching), ensuring a responsive user interface.
*   **RSpec & Capybara:** Comprehensive testing suite to ensure code quality, reliability, and maintainability.
*   **Internationalization (I18n):** Built with multi-language support in mind from the ground up.
*   **Admin Panel (ActiveAdmin/Rails Admin):** A powerful backend interface for platform administrators to manage content, users, orders, and monitor system health.
*   **SEO Optimization:** Clean URLs, meta-tag management, and sitemap generation to ensure discoverability.

## 🛠️ Installation

Ready to get your hands dirty and cultivate your own AetherBloom development environment? Follow these detailed instructions.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version `3.2.2` (or compatible `3.x.x`). We recommend using `rbenv` or `RVM` for managing Ruby versions.
    ```bash
    ruby -v # Check your Ruby version
    ```
*   **Ruby on Rails:** Version `7.0.x`.
    ```bash
    rails -v # Check your Rails version
    ```
*   **PostgreSQL:** Version `14.x` or later. Ensure it's running and you have appropriate user permissions.
    ```bash
    psql --version # Check your PostgreSQL version
    ```
*   **Node.js:** Version `16.x` or later (required by Yarn and some frontend tooling).
    ```bash
    node -v # Check your Node.js version
    ```
*   **Yarn:** Version `1.22.x` or later (for managing JavaScript packages).
    ```bash
    yarn -v # Check your Yarn version
    ```
*   **Git:** For cloning the repository.
    ```bash
    git --version # Check your Git version
    ```
*   **ImageMagick:** For image processing (e.g., resizing, formatting).
    ```bash
    magick --version # Check your ImageMagick version (or identify --version)
    ```
    *   **macOS:** `brew install imagemagick`
    *   **Ubuntu/Debian:** `sudo apt-get update && sudo apt-get install imagemagick`
    *   **Fedora/CentOS:** `sudo dnf install ImageMagick`

### Step-by-Step Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/aetherbloom-gg60ayl.git
    cd aetherbloom-gg60ayl
    ```

2.  **Install Ruby Gems:**
    This command reads the `Gemfile` and installs all necessary Ruby dependencies.
    ```bash
    bundle install
    ```

3.  **Install JavaScript Packages:**
    This command reads `package.json` and installs all Node.js/JavaScript dependencies.
    ```bash
    yarn install
    ```

4.  **Database Setup:**
    AetherBloom uses PostgreSQL. You'll need to create a database and run migrations.

    *   **Create Database User (if necessary):** If you don't have a PostgreSQL user for development, or your default user lacks privileges, you might need to create one. For simplicity, many developers use their system username with no password, or a specific `aetherbloom_user` with a password.
        ```bash
        # From your terminal, assuming you have appropriate permissions
        sudo -u postgres psql
        # Inside psql:
        CREATE USER aetherbloom_user WITH PASSWORD 'your_secure_password';
        ALTER ROLE aetherbloom_user SET client_encoding TO 'utf8';
        ALTER ROLE aetherbloom_user SET default_transaction_isolation TO 'read committed';
        ALTER ROLE aetherbloom_user SET timezone TO 'UTC';
        \q
        ```
    *   **Configure Database Credentials:**
        Edit `config/database.yml` to match your PostgreSQL setup. The development section typically looks like this (adjust `username` and `password` if you created a specific user):
        ```yaml
        development:
          adapter: postgresql
          encoding: unicode
          database: aetherbloom_development
          pool: 5
          username: aetherbloom_user # Or your system username
          password: your_secure_password # If you set one
          host: localhost
        ```
    *   **Create Databases:**
        ```bash
        rails db:create
        ```
    *   **Run Migrations:**
        ```bash
        rails db:migrate
        ```
    *   **Seed the Database (Optional but Recommended):**
        To populate your development database with some initial data (e.g., admin users, sample products, categories), run the seed file.
        ```bash
        rails db:seed
        ```
        *Note: Check `db/seeds.rb` for what data will be created.*

5.  **Environment Variables:**
    AetherBloom relies on several environment variables for sensitive data and API keys (e.g., `SECRET_KEY_BASE`, `STRIPE_PUBLIC_KEY`, `STRIPE_SECRET_KEY`, AWS S3 credentials for Active Storage).

    *   Create a `.env` file in the root directory of the project. This file is ignored by Git (`.gitignore`).
    *   Populate it with your development keys. A `.env.example` file should be available in the repository as a guide.
        ```ini
        # .env
        SECRET_KEY_BASE="your_generated_secret_key_base" # Generate with `rails secret`
        DATABASE_URL="postgres://aetherbloom_user:your_secure_password@localhost:5432/aetherbloom_development"

        # Stripe API Keys (replace with your actual development keys)
        STRIPE_PUBLIC_KEY="pk_test_..."
        STRIPE_SECRET_KEY="sk_test_..."

        # AWS S3 for Active Storage (if enabled for development)
        AWS_ACCESS_KEY_ID="your_aws_access_key"
        AWS_SECRET_ACCESS_KEY="your_aws_secret_key"
        AWS_REGION="your_aws_region"
        AWS_BUCKET="your_aws_bucket_name"

        # Other API keys as needed
        # MAILER_SENDER_EMAIL="notifications@aetherbloom.com"
        ```
    *   **Important:** Never commit your `.env` file to version control.

6.  **Start the Rails Server:**
    Once everything is set up, you can start the local development server.
    ```bash
    rails s
    ```
    You should now be able to access AetherBloom in your browser at `http://localhost:3000`.

7.  **Run Tests (Optional but Recommended):**
    To ensure everything is working correctly and to verify the codebase's integrity:
    ```bash
    bundle exec rspec
    ```

### Troubleshooting Common Issues

*   **"Error: `PG::ConnectionBad`"**:
    *   Ensure PostgreSQL is running (`pg_ctl -D /usr/local/var/postgres start` or `sudo systemctl start postgresql`).
    *   Verify your `database.yml` credentials (username, password, host) are correct and match your PostgreSQL setup.
    *   Check if the database exists (`rails db:create`).
*   **"Error: `Bundler::GemNotFound`"**:
    *   Run `bundle install` again to ensure all gems are installed.
    *   Check your Ruby version and ensure it matches the one specified in the `Gemfile` (e.g., `ruby '3.2.2'`). Use `rbenv global 3.2.2` or `rvm use 3.2.2` if needed.
*   **Frontend Asset Issues (CSS/JS not loading):**
    *   Ensure `yarn install` completed successfully.
    *   Check your browser's developer console for errors.
    *   Make sure the Rails server is running.
*   **`SECRET_KEY_BASE` Error:**
    *   Ensure you have a `SECRET_KEY_BASE` set in your `.env` file. Generate one using `rails secret`.

## 🤝 Contributing

AetherBloom is an ambitious project, and we welcome contributions from the community! Whether you're a seasoned Rails developer, a frontend wizard, a QA specialist, or a passionate designer, your input is invaluable.

### Code of Conduct

To foster an open and welcoming environment, we have adopted a Code of Conduct. Please read the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) file (or link to it if it exists) before contributing. We expect all contributors to adhere to these guidelines.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `aetherbloom-gg60ayl` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your-username/aetherbloom-gg60ayl.git
    cd aetherbloom-gg60ayl
    ```
3.  **Create a Feature Branch:** Always create a new branch for your feature or bug fix. Use descriptive names (e.g., `feature/add-wishlist`, `bugfix/payment-error`).
    ```bash
    git checkout -b feature/your-awesome-feature
    ```
4.  **Make Your Changes:**
    *   Write clean, readable, and well-commented code.
    *   Follow our coding style guidelines (we generally adhere to community standards and RuboCop).
    *   **Write Tests:** For any new features or bug fixes, please write corresponding tests (RSpec for backend, Capybara for integration). This is crucial for maintaining code quality and preventing regressions.
    *   Run the test suite locally: `bundle exec rspec`
    *   Lint your code: `bundle exec rubocop` (for Ruby) and `yarn lint` (if ESLint is configured for JS).
5.  **Commit Your Changes:**
    Write clear and concise commit messages. A good commit message explains *what* was changed and *why*.
    ```bash
    git add .
    git commit -m "feat: Add user wishlists functionality"
    ```
6.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-awesome-feature
    ```
7.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub and click the "Compare & pull request" button.
    *   Provide a detailed description of your changes, including:
        *   What problem does this PR solve?
        *   How does it solve it?
        *   Any relevant screenshots or GIFs for UI changes.
        *   Any known limitations or considerations.
        *   Reference any related issues (e.g., `Closes #123`).
    *   Ensure your PR targets the `main` branch of the original `aetherbloom-gg60ayl` repository.

### Reporting Bugs

If you find a bug, please open an issue on our [GitHub Issues](https://github.com/your-username/aetherbloom-gg60ayl/issues). Provide as much detail as possible, including:
*   A clear and concise description of the bug.
*   Steps to reproduce the behavior.
*   Expected behavior.
*   Screenshots or animated GIFs if applicable.
*   Your operating system and browser.

### Suggesting Enhancements

We love new ideas! If you have a feature request or an idea for an enhancement, please open an issue on our [GitHub Issues](https://github.com/your-username/aetherbloom-gg60ayl/issues). Describe your suggestion clearly and explain why you think it would be valuable to AetherBloom.

### Good First Issues

Look out for issues labeled `good first issue` or `help wanted` on our issue tracker. These are great starting points for new contributors to get familiar with the codebase.

## 🙏 Acknowledgements

AetherBloom wouldn't be possible without the incredible open-source community. We extend our deepest gratitude to:

*   The Ruby on Rails Core Team and contributors for creating such an elegant and powerful framework.
*   The developers behind PostgreSQL, Redis, Devise, Stripe Ruby Gem, ActiveAdmin, Sidekiq, Stimulus, Tailwind CSS, and countless other libraries and tools that empower this project.
*   Our early supporters, testers, and visionaries who believe in the AetherBloom dream.

## 📄 License

This project is licensed under the [MIT License](LICENSE.md).

## ✉️ Contact

For any inquiries, collaborations, or just to say hello, please reach out to:

*   **Project Lead:** [Your Name/Team Name]
*   **Email:** [contact@aetherbloom.com]
*   **GitHub Issues:** [https://github.com/your-username/aetherbloom-gg60ayl/issues](https://github.com/your-username/aetherbloom-gg60ayl/issues)

---

**AetherBloom - Cultivating Creativity, Connecting Souls.**