package com.example.demo;
import org.springframework.web.bind.annotation.*;
@RestController
@RequestMapping("/api")
public class RegistrationController {
   @GetMapping
   public String home() {
   	return "Event Registration Service is running successfully";
   }
   @PostMapping("/register")
   public String register(@RequestBody Student student) {
       return "Registration Successful!\n\n"
               + "Name: " + student.getName()
               + "\nEmail: " + student.getEmail()
               + "\nDepartment: " + student.getDepartment()
               + "\nEvent: " + student.getEvent();
   }
}
