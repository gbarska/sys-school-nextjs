# --- Next.js / Docker Compose Variables ---
# Set the port the Next.js app will run on (Default: 3000)
# PORT=3000

# --- PostgreSQL Database Configuration ---
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DB=dbname

# --- Prisma Database URL (for use by Next.js/Prisma locally) ---
DATABASE_URL="postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@localhost:5432/${POSTGRES_DB}?schema=public"


## Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=clerk_Key_goes_here
CLERK_SECRET_KEY=clerk_secret_goes_here

# Cloudinary
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME="cloudinary_cloud_name_goes_here"

