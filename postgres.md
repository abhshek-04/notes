# postgres

1 npm i prisma 
2 npm i @prisma/client
3 npx prisma init
4 # check docker is install 
5 docker run --name my-postgres -e POSTGRES_USER=myuser -e POSTGRES_PASSWORD=mypassword -p 5432:5432 -d postgres

# example 
 docker run --name bookBazaar \
  -e POSTGRES_USER=myuser \
  -e POSTGRES_PASSWORD=book1234 \
  -e POSTGRES_DB=bookbazaar \
  -p 5434:5432 \
  -d postgres


6 npx prisma generate 
7 npx prisma migrate dev

8 npx prisma db push