"# My DevOps Application" 

# Add deployment information to README
cat >> README.md << 'EOF'

## Deployments

### GitHub Pages
Live URL: https://manassehsarfo.github.io/my-devops-app/

### AWS EC2
URL: http://YOUR_EC2_IP
EOF

git add README.md
git commit -m "Update README with deployment URLs"
git push origin main 