### User_model
 - firstname
 - lastname
 - pitt_id
 - [m]login()


### Teachingassistant_model -> [User_model](#User_model)
 - _firstname_
 - _lastname_
 - _pitt_id_
 - instructor_list

### Instructor_model -> [User_model](#User_model)
 - _firstname_
 - _lastname_
 - _pitt_id_
 - class_list

### Class_model
 - class_num
 - class_name
 - assignment_list
 - instructor
 - student_list

### Assignment_model
 - name
 - expected_src_file_list
 - deduction_list
 - deduction_list_extra
 - status_list_not_submitted
 - status_list_not_autograded
 - status_list_just_autograded
 - status_list_all_done
 - [m]add_dection()

### Deduction_model
 - add_point
 - reason_text
 - created_by
 - created_timestamp

### Gradingresult_model
 - run_time: [int:second]
 - graded_by
 - timestamp
 - feedback_text
 - score
 - deducted_list

### Submission_model
 - by_student
 - from_assignment
 - version_num
 - result_human
 - result_machine
 - submit_timestamp




 