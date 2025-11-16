# primsa

what is model 

model is a represent different table  , and inside your database where you can store your data . and each model is essentially composed of a bunch of different fields.



exmaple 

model User {
   `filed`    `type`    `atribute`

    id        Int         @id @default

            `typeModifire`

    name      String?       
    email     String
    etc 
}



model User {
    model User
    id int
    name String
    email
    Post post[]

}


model Post{
    rating Float
    createdAT DateTime
    updatedAT DateTIme
    author User  @relation(fields: [userId]  , references: [id])
    userId Int 
}

#prisma relationships

there are three types of relation

1 one-to-many  -> which is where a post has one author
2 many-to-many -> 
3 one-to-relationship