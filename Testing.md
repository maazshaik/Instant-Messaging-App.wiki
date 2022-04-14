# Test Cases: 

## Integration Testing
Integration testing is the case where different modules or components of a software application are tested as a whole entity. The following are the Integration tests that have been performed.

1. The first test is testing the **create_user** method in our communication module. Create_user basically takes username as an input and returns a dictionary of userid and username. The userid is based on the total number of users in the DB. Two tests have been written to check if the correct dictionary is being returned. Below is one of the code snippets.

    `self.assertEqual(Comm.create_user("user3"), {"id": int(redis_connection.get("total_users").decode("utf-8")) , "username": "user3"})`

1. The next test is to test the working of **send_message** and **get_message** in our communication module. To perform this test, we first need to manually create two users and create a room between them and one of the users sends the message to the room using the send_message method and using the get_message and we check if the message received using the get_message method is same as the message sent using  the send_message. 

     `Comm.send_message(room_id['id'], "Hello", 1.1, userid1)`

     `message = [{'user_details': userid1, 'message': 'Hello', 'timestamp': 1.1, 'room_details': str(userid1)+':'+str(userid2)}]`

     `self.assertEqual(Comm.get_message(room_id['id']), message)`

1. The next test is to test the functioning of **add_to_friends_list** and **get_friend_list** in the communication module. To perform this test, we first manually create two users and add one of the users to the friends list of the other user using the add_to_friends_list method and by using the get_friend_list method, we check if the user is added to the friend list or not.

     `Comm.add_to_friends_list(userid1, userid2, 'user7', 'user8')`

     `user_id_list, users = Comm.get_friend_list(userid1, 'user7')`

     `self.assertEqual(users, ['user8'])`

     `self.assertEqual(user_id_list, [userid2])`

1. The next test is to check if a user already exists using the **get_userid** method in the communication module. To perform this test, we test two instances, one is creating a user and checking if that userkey is in the DB or not. The second instance is checking the DB for a user that has not been created.

     `Comm.create_user('Abhi')`

     `u1 = Comm.get_userid(Comm.make_username_key('Abhi'))`

     `self.assertTrue(u1 is not None)`

     `u2 = Comm.get_userid(Comm.make_username_key('Abhi1'))`

     `self.assertTrue(u2 is None)`

## Unit Testing 

Unit testing is the case where we test small pieces of code. The following are the unit tests that have been performed on our application.

1. The first test is on the **make_username_key** method in the communication module. This method takes the username as input and outputs in the format ‘username:name’. If the username is none, it should return none. To check the functionality, we have created two cases, one is checking if it is returning a correct format for a given name and the other is checking if it is returning null for a null username.

     `self.assertEqual(Comm.make_username_key('test'), 'username:test')`

     `self.assertTrue(Comm.make_username_key('') is None)`


1. The next test is on the **decode** function in the communication module. It takes the input in the byte format, let's say as ‘user:1’ and returns the ID of the user. To test this functionality, we have given a byte format input and checked if we are correctly getting the ID of that user.

     `self.assertEqual(Comm.decode(b'user1:1'), 1)`

1. The next test is on the **get_room_id** function in the communication module. This function takes the user IDs of two users as inputs and returns the room ID for that chat. The functionality of the method is that it takes two IDs and returns a string ‘id1:id2’ where id1 < id2 and the method return None when both the IDs are the same and the method also returns None when one of the IDs given is Not a Number(NaN). All the functionalities mentioned above are being covered by the test cases that have been written.

     `self.assertEqual(Comm.get_room_id(2,1), '1:2')`

     `self.assertTrue(Comm.get_room_id(2, 2) is None)`

     `self.assertTrue(Comm.get_room_id(2, math.nan) is None)`

## Screenshot of Tests Passing

<img width="1000" alt="image" src=" https://github.com/maazshaik/chat_app/blob/test_cases/Screen%20Shot%202022-04-14%20at%202.22.56%20PM.png">
