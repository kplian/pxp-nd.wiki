When you need your backend ready for production or test environments, you need to build the application first and then publish:

- Go to your main backend folder
- Build code
> npm run build
- Publish backend using pm2
> * pm2 stop 0
> * pm2 start 0
- Test your backend
> Ex: http://localhost:30000/