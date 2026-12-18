# kra-ecomply

Turning Kenyan mobile money and bank statements into eTIMS-compliant invoices, so that small traders can file KRA returns without doing it by hand.

Built with [Abubakar-devfroge](https://github.com/Abubakar-devfroge).

## The problem

A large share of Kenyan small business revenue arrives through M-Pesa. KRA's eTIMS system expects invoices. Most small traders are left reconciling the two manually, transaction by transaction, which is slow enough that many simply don't.

## What we tried first, and why it didn't work

The original design connected directly to a Safaricom API: a trader enters their number, their M-Pesa activity is read automatically, and invoices are generated as transactions arrive.

That approach is not viable. Programmatic access to a person's M-Pesa transaction messages is not something a third-party application can legitimately obtain — reading someone's messages on their behalf is not a permission that is available, regardless of consent flow.

This is worth stating plainly, because it is the first design most people reach for and the constraint is legal rather than technical. No amount of engineering gets around it.

## What it does instead

The trader uploads their own statement — M-Pesa, bank, or Airtel Money. From there:

1. **Upload** a statement through the web interface

2. 2. **Extract** transactions from it
  
   3. 3. **Generate** an eTIMS-compliant invoice from the extracted data
     
      4. 4. **File** the return with KRA
        
         5. Putting the upload in the user's hands keeps the data flow consensual and removes the dependency on access that was never going to be granted.
        
         6. ## Status
        
         7. - Statement upload — **done**
           
            - - Transaction extraction — **done**
             
              - - eTIMS invoice generation — **done**
               
                - - KRA return filing — **not yet implemented**
                 
                  - - Uploaded-statement history view — **planned**
                   
                    - The filing step is the remaining piece.
                   
                    - ## Stack
                   
                    - Django, SQLite, deployed to Railway.
                   
                    - ## Running it locally
                   
                    -     pip install -r requirements.txt
                   
                    -     python manage.py migrate
                   
                    -     python manage.py runserver
                   
                    - `create_superuser.py` sets up a default admin user.
                   
                    - ## Note
                   
                    - This is working software for a real compliance problem, not tax advice. Anyone using it to file returns remains responsible for the accuracy of what they submit.
                    - 
