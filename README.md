/** @type {import('next').NextConfig} */
const nextConfig = {
  // Proxy /api calls to the Express backend during dev
  async rewrites() {
    return process.env.NODE_ENV === "development"
      ? [{ source: "/api/:path*", destination: "http://localhost:4000/api/:path*" }]
      : [];
  },
};

export default nextConfig;
