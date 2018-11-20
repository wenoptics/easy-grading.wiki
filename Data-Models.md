### Student_model
 - firstname
 - lastname
 - pitt_id

### Teachingassistant_model -> [Student_model](#Student_model)
 - _firstname_
 - _lastname_
 - _pitt_id_
 - instructor_list

### Instructor_model
 - firstname
 - lastname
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

### Deduction_model
 - add_point
 - reason_text
 - created_by
 - created_timestamp

### Gradingresult_model
 - graded_by
 - timestamp
 - feedback_text
 - score

### Submission_model
 - from_assignment
 - version_num
 - result_human
 - result_machine
 - submit_timestamp
 