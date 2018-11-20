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
 - deductions
 - deductions_extra

### Deduction_model
 - add_point
 - reason_text
 - created_by
 - created_timestamp

### Submission_model
 - from_assignment
 - version_num
 - feedback_human_text
 - feedback_machine_text
 - score_machine
 - score_final
 - submit_timestamp
 